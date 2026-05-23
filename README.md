# Anime Infinite 整合遊戲平台

> 戰鬥類主題的 Web、Roblox、Discord 三端聯動遊戲平台

## 📋 專案概述

Anime Infinite 是一個完整的遊戲服務平台，整合了：
- 🌐 **Web 官方網站** - 玩家入口、儲值商城、會員中心
- 🎮 **Roblox 遊戲伺服器** - 主要遊戲體驗
- 💬 **Discord 社群** - 玩家社群互動

### 核心特色

✨ **多方帳號綁定** - 支援 Email、Google、Discord、Roblox 五大驗證  
💰 **整合儲值系統** - 安全的金流處理與點數發放  
🎁 **福利兌換系統** - 10 碼兌換碼自動生成與管理  
🔔 **雙向通知系統** - 管理員與玩家即時溝通  
🛡️ **12 階層權限系統** - 從一般玩家到總管理員  
📊 **企業級後台** - 完整的數據分析與管理工具  
🔒 **OWASP 安全標準** - 三層驗證、AES-256 加密

## 🚀 快速開始

### 系統需求

- **Web 伺服器**: Apache 2.4+ 或 Nginx 1.18+
- **PHP**: 7.4+ (建議 8.0+)
- **MySQL**: 5.7+ 或 MariaDB 10.3+
- **Node.js**: 16.0+ (Discord Bot)

### 1. 資料庫安裝

```bash
# 登入 MySQL
mysql -u root -p

# 建立資料庫
CREATE DATABASE anime_infinite CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 匯入資料庫結構
mysql -u root -p anime_infinite < database/migrations/001_create_core_tables.sql
```

### 2. 配置檔案設定

```bash
# 複製配置範例
cp config/config.php.example config/config.php

# 編輯配置檔案
nano config/config.php
```

**必須修改的關鍵配置：**

```php
// 資料庫連線
define('DB_HOST', 'localhost');
define('DB_NAME', 'anime_infinite');
define('DB_USER', 'your_db_user');
define('DB_PASS', 'your_db_password');

// 安全密鑰（請務必修改！）
define('ENCRYPTION_KEY', 'your-32-character-encryption-key');
define('JWT_SECRET', 'your-jwt-secret-key');

// 網站 URL
define('BASE_URL', 'https://your-domain.com');
```

### 3. Web 伺服器部署

#### 選項 A：使用 Oracle Cloud（免費推薦）

1. 註冊 Oracle Cloud Always Free Tier
2. 建立 Compute Instance (Ubuntu 24.04)
3. 安裝 LAMP Stack：

```bash
# 更新系統
sudo apt update && sudo apt upgrade -y

# 安裝 Apache, MySQL, PHP
sudo apt install apache2 mysql-server php php-mysql php-curl php-gd php-mbstring php-xml -y

# 啟用 Apache 模組
sudo a2enmod rewrite
sudo systemctl restart apache2

# 設定防火牆
sudo ufw allow 'Apache Full'
sudo ufw allow OpenSSH
sudo ufw enable
```

4. 部署專案：

```bash
# 上傳專案到伺服器
cd /var/www/html
sudo rm index.html
sudo git clone <your-repo> .

# 設定權限
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

#### 選項 B：使用 InfinityFree（免費虛擬主機）

1. 註冊 InfinityFree 帳號
2. 建立網站並取得 FTP 帳號
3. 使用 FileZilla 上傳專案到 `htdocs/` 目錄
4. 使用 cPanel 匯入資料庫

### 4. Discord Bot 部署

```bash
# 進入 Bot 目錄
cd discord-bot

# 安裝依賴
npm install

# 複製環境變數範例
cp .env.example .env

# 編輯環境變數
nano .env
```

**填入 Discord Bot 資訊：**

```env
DISCORD_BOT_TOKEN=your_bot_token
WEB_API_URL=https://your-domain.com
API_SECRET=your_api_secret
```

**啟動 Bot：**

```bash
# 開發環境
npm run dev

# 生產環境（使用 PM2）
npm install -g pm2
pm2 start bot.js --name anime-infinite-bot
pm2 save
pm2 startup
```

### 5. 建立初始管理員帳號

```sql
-- 登入 MySQL 並執行以下 SQL

-- 1. 建立管理員用戶
INSERT INTO users (email, password_hash, username, role_id, status) 
VALUES (
    'admin@anime-infinite-corp.com',
    '$2y$12$YOUR_HASHED_PASSWORD_HERE',  -- 使用 PHP password_hash() 生成
    'SuperAdmin',
    12,  -- 總管理員
    'active'
);

-- 2. 取得剛建立的用戶 ID
SET @admin_user_id = LAST_INSERT_ID();

-- 3. 建立管理員帳號
INSERT INTO admin_accounts (user_id, corp_email, admin_password_hash, security_code_hash, can_impersonate) 
VALUES (
    @admin_user_id,
    'admin@anime-infinite-corp.com',
    '$2y$12$YOUR_ADMIN_PASSWORD_HASH',  -- 第二層密碼
    '$2y$12$YOUR_SECURITY_CODE_HASH',   -- 第三層安全碼
    TRUE
);
```

**生成密碼雜湊值：**

```php
<?php
// 在 PHP 中執行
echo password_hash('your_password', PASSWORD_BCRYPT);
?>
```

## 📁 專案結構

```
anime-infinite-platform/
├── config/                 # 配置文件
│   └── config.php         # 主配置
├── database/              # 資料庫
│   ├── migrations/        # 表結構
│   └── seeds/            # 測試數據
├── public/                # Web 根目錄
│   ├── index.php         # 首頁
│   ├── pages/            # 頁面
│   │   ├── dashboard.php # 會員中心
│   │   ├── login.php     # 登入
│   │   └── store.php     # 商城
│   └── assets/           # 靜態資源
│       ├── css/          # 樣式
│       ├── js/           # 腳本
│       └── images/       # 圖片
├── api/                   # API 端點
│   ├── auth/             # 認證相關
│   ├── admin/            # 後台 API
│   ├── game/             # 遊戲相關
│   ├── payment/          # 金流處理
│   ├── rewards/          # 兌換碼
│   ├── notifications/    # 通知系統
│   └── utils/            # 工具類
│       ├── Database.php  # 資料庫
│       ├── Security.php  # 安全
│       └── Logger.php    # 日誌
├── admin/                 # 管理後台
│   ├── login.php         # 管理員登入
│   ├── dashboard.php     # 儀表板
│   ├── users.php         # 用戶管理
│   └── codes.php         # 兌換碼管理
├── discord-bot/           # Discord Bot
│   ├── bot.js            # 主程式
│   ├── package.json      # 依賴
│   └── .env.example      # 環境變數範例
└── logs/                  # 日誌文件
```

## 🔧 核心功能配置

### 金流整合（以 TapPay 為例）

在 `config/config.php` 中配置：

```php
define('PAYMENT_GATEWAY', 'tappay');
define('PAYMENT_PARTNER_KEY', 'your_partner_key');
define('PAYMENT_MERCHANT_ID', 'your_merchant_id');
define('PAYMENT_WEBHOOK_SECRET', 'your_webhook_secret');
```

### OAuth 整合

#### Google OAuth

1. 前往 [Google Cloud Console](https://console.cloud.google.com/)
2. 建立專案並啟用 Google+ API
3. 建立 OAuth 2.0 憑證
4. 在 `config/config.php` 填入：

```php
define('GOOGLE_CLIENT_ID', 'your_client_id');
define('GOOGLE_CLIENT_SECRET', 'your_client_secret');
define('GOOGLE_REDIRECT_URI', BASE_URL . '/api/auth/google/callback');
```

#### Discord OAuth

1. 前往 [Discord Developer Portal](https://discord.com/developers/applications)
2. 建立應用程式
3. 在 OAuth2 設定中添加 Redirect URL
4. 配置：

```php
define('DISCORD_CLIENT_ID', 'your_client_id');
define('DISCORD_CLIENT_SECRET', 'your_client_secret');
define('DISCORD_REDIRECT_URI', BASE_URL . '/api/auth/discord/callback');
```

### Roblox 整合

1. 取得 Roblox API Key
2. 配置遊戲 ID：

```php
define('ROBLOX_API_KEY', 'your_api_key');
define('ROBLOX_GAME_ID', 'your_game_id');
```

## 🛡️ 安全建議

### 必做項目

1. **修改所有預設密鑰**
   - `ENCRYPTION_KEY`
   - `JWT_SECRET`
   - 資料庫密碼

2. **啟用 HTTPS**
   ```bash
   # 使用 Let's Encrypt
   sudo apt install certbot python3-certbot-apache
   sudo certbot --apache -d your-domain.com
   ```

3. **設定防火牆**
   ```bash
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw allow 22/tcp
   sudo ufw enable
   ```

4. **定期備份資料庫**
   ```bash
   # 建立備份腳本
   nano /root/backup.sh
   ```
   
   ```bash
   #!/bin/bash
   mysqldump -u root -p anime_infinite | gzip > /backups/anime_infinite_$(date +%Y%m%d).sql.gz
   ```
   
   ```bash
   # 設定每日自動備份
   crontab -e
   0 2 * * * /root/backup.sh
   ```

## 📊 維護與監控

### 查看日誌

```bash
# 應用程式日誌
tail -f logs/$(date +%Y-%m-%d).log

# Apache 錯誤日誌
tail -f /var/log/apache2/error.log

# MySQL 日誌
tail -f /var/log/mysql/error.log
```

### 效能優化

1. **啟用 OPcache**（php.ini）：
   ```ini
   opcache.enable=1
   opcache.memory_consumption=128
   opcache.max_accelerated_files=10000
   ```

2. **MySQL 調優**（my.cnf）：
   ```ini
   innodb_buffer_pool_size=256M
   max_connections=150
   ```

3. **啟用 Gzip 壓縮**（Apache）：
   ```apache
   <IfModule mod_deflate.c>
     AddOutputFilterByType DEFLATE text/html text/css application/javascript
   </IfModule>
   ```

## 🐛 常見問題

### 1. 資料庫連線失敗

**症狀**：顯示「資料庫連線失敗」

**解決方法**：
- 檢查 `config/config.php` 中的資料庫設定
- 確認 MySQL 服務正在運行：`sudo systemctl status mysql`
- 檢查用戶權限：`GRANT ALL ON anime_infinite.* TO 'user'@'localhost';`

### 2. 權限錯誤

**症狀**：無法寫入檔案或上傳

**解決方法**：
```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
sudo chmod -R 777 /var/www/html/logs
sudo chmod -R 777 /var/www/html/public/uploads
```

### 3. Discord Bot 無法連線

**症狀**：Bot 離線或無回應

**解決方法**：
- 檢查 `.env` 中的 `DISCORD_BOT_TOKEN` 是否正確
- 確認 Bot 有足夠的權限
- 查看 Bot 日誌：`pm2 logs anime-infinite-bot`

### 4. OAuth 登入失敗

**症狀**：點擊 Google/Discord 登入後無反應

**解決方法**：
- 檢查 Redirect URI 是否與設定一致
- 確認 OAuth 應用程式狀態為「已發布」
- 檢查瀏覽器 Console 錯誤訊息

## 📞 技術支援

- **文檔**: 請參閱 `/docs` 目錄
- **問題回報**: 使用 GitHub Issues
- **社群討論**: Discord 伺服器

## 📄 授權

本專案採用 MIT 授權條款

## 🙏 致謝

感謝所有貢獻者和開源社群的支持！

---

**最後更新**: 2024-05-20  
**版本**: 1.0.0
