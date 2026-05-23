# 🚀 Anime Infinite 快速安裝指南

> 5 分鐘快速啟動您的遊戲平台

## ⚡ 快速安裝（適合測試環境）

### 步驟 1：上傳專案
```bash
# 解壓縮並上傳到您的 Web 伺服器
cd /var/www/html
# 上傳整個 anime-infinite-platform 資料夾
```

### 步驟 2：建立資料庫
```bash
# 登入 MySQL
mysql -u root -p

# 執行以下 SQL
CREATE DATABASE anime_infinite CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'anime_user'@'localhost' IDENTIFIED BY 'your_strong_password';
GRANT ALL PRIVILEGES ON anime_infinite.* TO 'anime_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# 匯入資料庫結構
mysql -u anime_user -p anime_infinite < database/migrations/001_create_core_tables.sql

# （可選）匯入測試數據
mysql -u anime_user -p anime_infinite < database/seeds/test_data.sql
```

### 步驟 3：配置網站
```bash
# 編輯配置文件
nano config/config.php

# 必須修改以下項目：
# - DB_USER（剛才建立的用戶名）
# - DB_PASS（剛才設定的密碼）
# - ENCRYPTION_KEY（生成 32 字元隨機字串）
# - JWT_SECRET（生成 64 字元隨機字串）
# - BASE_URL（您的網站網址）
```

**快速生成隨機密鑰：**
```php
<?php
// 在任何 PHP 環境執行
echo "ENCRYPTION_KEY: " . bin2hex(random_bytes(16)) . "\n";
echo "JWT_SECRET: " . bin2hex(random_bytes(32)) . "\n";
?>
```

### 步驟 4：設定權限
```bash
# 設定擁有者
sudo chown -R www-data:www-data /var/www/html

# 設定權限
sudo chmod -R 755 /var/www/html
sudo chmod -R 777 /var/www/html/logs
sudo chmod -R 777 /var/www/html/public/uploads

# 建立必要目錄
mkdir -p logs public/uploads storage/cache backups
```

### 步驟 5：建立管理員帳號
```sql
-- 登入 MySQL 並執行

-- 方法 A：使用 PHP 生成密碼雜湊
-- 在瀏覽器訪問：http://your-site.com/generate-hash.php
-- 或執行：php -r "echo password_hash('your_password', PASSWORD_BCRYPT);"

-- 方法 B：直接插入（此範例密碼為 admin123456）
INSERT INTO users (email, password_hash, username, role_id, status) 
VALUES (
    'admin@anime-infinite-corp.com',
    '$2y$12$LQv3c1yqBWVHxkd0LHAkCOYz6TcXY3MwEcLwcNMnHLOcVc3aP4bNm',
    'SuperAdmin',
    12,
    'active'
);

SET @admin_id = LAST_INSERT_ID();

INSERT INTO admin_accounts (user_id, corp_email, admin_password_hash, security_code_hash, can_impersonate) 
VALUES (
    @admin_id,
    'admin@anime-infinite-corp.com',
    '$2y$12$LQv3c1yqBWVHxkd0LHAkCOYz6TcXY3MwEcLwcNMnHLOcVc3aP4bNm',
    '$2y$12$LQv3c1yqBWVHxkd0LHAkCOYz6TcXY3MwEcLwcNMnHLOcVc3aP4bNm',
    TRUE
);
```

**預設登入資訊（請立即修改）：**
- 企業信箱：`admin@anime-infinite-corp.com`
- 管理密碼：`admin123456`
- 安全碼：`admin123456`

### 步驟 6：啟動 Discord Bot（可選）
```bash
cd discord-bot
npm install
cp .env.example .env
nano .env  # 填入 Discord Bot Token

# 測試運行
npm start

# 或使用 PM2 背景運行
npm install -g pm2
pm2 start bot.js --name anime-infinite-bot
pm2 save
```

### 步驟 7：訪問網站
- **前台首頁**：http://your-site.com/
- **管理後台**：http://your-site.com/admin/login.php

---

## 🎯 測試清單

安裝完成後請測試：

- [ ] 前台首頁正常顯示
- [ ] 可以註冊新用戶
- [ ] 可以登入
- [ ] 會員中心可訪問
- [ ] 管理後台可登入（三層驗證）
- [ ] 資料庫連線正常

---

## 🔧 常見問題快速修復

### 問題 1：顯示空白頁
```bash
# 檢查錯誤日誌
tail -f /var/log/apache2/error.log
tail -f logs/$(date +%Y-%m-%d).log

# 確認 PHP 錯誤顯示
php -v
php -m  # 檢查模組
```

### 問題 2：資料庫連線失敗
```bash
# 測試連線
mysql -u anime_user -p anime_infinite

# 確認用戶權限
SHOW GRANTS FOR 'anime_user'@'localhost';
```

### 問題 3：檔案權限錯誤
```bash
# 重新設定
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
sudo chmod -R 777 /var/www/html/logs
```

### 問題 4：.htaccess 不生效
```bash
# 確認 Apache 已啟用 mod_rewrite
sudo a2enmod rewrite
sudo systemctl restart apache2

# 確認 AllowOverride 設定
sudo nano /etc/apache2/sites-available/000-default.conf
# 添加：
# <Directory /var/www/html>
#     AllowOverride All
# </Directory>
```

---

## 📦 測試數據說明

如果您匯入了測試數據（test_data.sql），可使用以下帳號：

| Email | 密碼 | 身分 | 說明 |
|-------|------|------|------|
| player1@test.com | password123 | 一般使用者 | 基本玩家 |
| player2@test.com | password123 | VIP 使用者 | 已完成多項驗證 |
| youtuber@test.com | password123 | YouTuber | 內容創作者 |
| moderator@test.com | password123 | 社群領袖 | 版主 |
| admin@test.com | password123 | 基本管理員 | 管理員 |

**測試兌換碼：**
- `WELCOME100` - 新手福利 100 點
- `SPRING2024` - 春季活動（500 點 + 1000 遊戲幣）
- `VIP888` - VIP 專屬 5000 遊戲幣
- `TESTCODE01` - 測試碼 1000 點

---

## 🔒 安全提醒

⚠️ **測試完成後請務必：**

1. **修改所有預設密碼**
2. **更換 ENCRYPTION_KEY 和 JWT_SECRET**
3. **刪除測試數據**（如果在生產環境）
4. **啟用 HTTPS**
5. **設定防火牆**
6. **定期備份資料庫**

---

## 📚 下一步

安裝完成後，建議閱讀：

1. **README.md** - 完整功能說明
2. **DEPLOYMENT_CHECKLIST.md** - 生產環境部署清單
3. **PROJECT_SUMMARY.md** - 專案功能摘要

---

## 🆘 需要幫助？

- 檢查 `logs/` 目錄的錯誤日誌
- 參考 README.md 的常見問題章節
- 確認 PHP 和 MySQL 版本符合需求

---

**安裝完成後的第一件事：立即修改管理員密碼！**

祝您使用愉快！🎮
