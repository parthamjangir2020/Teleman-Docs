# Installation Guide

This comprehensive guide will walk you through installing and configuring Teleman AI on your server.

## 📋 Table of Contents

- [System Requirements](#system-requirements)
- [Pre-Installation Checklist](#pre-installation-checklist)
- [Installation Steps](#installation-steps)
- [Post-Installation Configuration](#post-installation-configuration)
- [Setting Up Queue Workers](#setting-up-queue-workers)
- [Troubleshooting Installation](#troubleshooting-installation)

---

## System Requirements

### Server Requirements

- **Operating System**: Linux (Ubuntu 20.04+ recommended), Windows Server, or macOS
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **PHP**: 8.2 or higher
- **Database**: MySQL 8.0+ or MariaDB 10.5+
- **Node.js**: 18.x or higher
- **NPM**: 9.x or higher
- **Composer**: 2.x or higher

### PHP Extensions Required

Make sure the following PHP extensions are installed and enabled:

- ✅ BCMath
- ✅ Ctype
- ✅ cURL
- ✅ DOM
- ✅ Fileinfo
- ✅ JSON
- ✅ Mbstring
- ✅ OpenSSL
- ✅ PCRE
- ✅ PDO
- ✅ PDO MySQL
- ✅ Tokenizer
- ✅ XML
- ✅ Redis (optional but recommended)

### Server Resources

**Minimum Requirements:**
- 2 GB RAM
- 2 CPU cores
- 20 GB disk space
- 100 Mbps network connection

**Recommended for Production:**
- 4 GB+ RAM
- 4+ CPU cores
- 50 GB+ SSD disk space
- 1 Gbps network connection

### External Services

- **Twilio Account** (Required for calling features)
  - Account SID
  - Auth Token
  - At least one phone number
- **Redis Server** (Recommended for queue processing)

---

## Pre-Installation Checklist

Before you begin, make sure you have:

- [ ] Root or sudo access to your server
- [ ] A domain name pointed to your server (recommended)
- [ ] SSL certificate (recommended for production)
- [ ] MySQL/MariaDB database created
- [ ] Database user with full privileges
- [ ] Twilio account credentials ready
- [ ] SMTP server details (for email notifications)

---

## Installation Steps

### Step 1: Download and Extract Files

Upload the Teleman AI application files to your web server.

```bash
# Navigate to your web directory
cd /var/www/

# Extract the application (if using archive)
unzip teleman-ai.zip
cd teleman-ai

# Or clone from repository (if applicable)
# git clone <repository-url> teleman-ai
# cd teleman-ai
```

### Step 2: Set File Permissions

Set the correct file permissions for Laravel:

```bash
# Set ownership (replace 'www-data' with your web server user)
sudo chown -R www-data:www-data /var/www/teleman-ai

# Set directory permissions
sudo find /var/www/teleman-ai -type d -exec chmod 755 {} \;

# Set file permissions
sudo find /var/www/teleman-ai -type f -exec chmod 644 {} \;

# Make storage and bootstrap/cache writable
sudo chmod -R 775 storage bootstrap/cache
```

**For Windows/Laragon:**
- Right-click on the `storage` and `bootstrap/cache` folders
- Properties → Security → Edit
- Grant "Full Control" to the web server user (e.g., IUSR)

### Step 3: Configure Web Server

#### For Apache

Create a virtual host configuration:

```apache
<VirtualHost *:80>
    ServerName your-domain.com
    ServerAlias www.your-domain.com
    DocumentRoot /var/www/teleman-ai/public

    <Directory /var/www/teleman-ai/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/teleman-error.log
    CustomLog ${APACHE_LOG_DIR}/teleman-access.log combined
</VirtualHost>
```

Enable required modules and restart:

```bash
sudo a2enmod rewrite
sudo a2ensite teleman-ai
sudo systemctl restart apache2
```

#### For Nginx

Create a server block configuration:

```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    root /var/www/teleman-ai/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

### Step 4: Install PHP Dependencies

```bash
cd /var/www/teleman-ai
composer install --no-dev --optimize-autoloader
```

For development environments:
```bash
composer install
```

### Step 5: Install Node.js Dependencies

```bash
npm install
```

### Step 6: Build Frontend Assets

```bash
# For production
npm run build

# For development (with hot reload)
npm run dev
```

### Step 7: Run Web Installer

Open your browser and navigate to your domain (e.g., `http://your-domain.com`). You will be automatically redirected to the installation wizard.

#### Installation Wizard Steps:

**Step 1: Requirements Check**

The installer will verify all system requirements:
- PHP version and extensions
- File permissions
- Server configuration

Make sure all checks pass (green checkmarks) before proceeding.

**Step 2: Database Configuration**

Enter your database connection details:

- **Database Host**: Usually `localhost` or `127.0.0.1`
- **Database Port**: Default is `3306`
- **Database Name**: The name of your MySQL database
- **Database Username**: Your MySQL username
- **Database Password**: Your MySQL password

Click "Test Connection" to verify credentials, then click "Next" to run migrations.

**Step 3: Administrator Account**

Create your admin account:

- **Name**: Your full name
- **Email**: Your email address (used for login)
- **Password**: Strong password (min. 8 characters)
- **Confirm Password**: Re-enter password

Click "Complete Installation" to finish.

### Step 8: Environment Configuration

After installation, review and update the `.env` file:

```bash
nano .env
```

**Important settings to configure:**

```env
# Application
APP_NAME="Teleman AI"
APP_ENV=production
APP_DEBUG=false  # Set to false in production!
APP_URL=https://your-domain.com

# Database (already configured by installer)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password

# Mail Configuration
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply@your-domain.com
MAIL_FROM_NAME="${APP_NAME}"

# Queue Configuration
QUEUE_CONNECTION=database  # Use 'redis' for better performance

# Redis (if using)
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# Session
SESSION_DRIVER=database
SESSION_LIFETIME=120

# Cache
CACHE_DRIVER=file  # Use 'redis' for production
```

**Clear configuration cache:**

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## Post-Installation Configuration

### 1. Set Up Cron Jobs

Add a cron job to run scheduled tasks:

```bash
# Edit crontab
crontab -e

# Add this line:
* * * * * cd /var/www/teleman-ai && php artisan schedule:run >> /dev/null 2>&1
```

### 2. Set Up Queue Workers

Queue workers process background jobs like sending campaigns.

**For Linux (using systemd):**

Create a systemd service file:

```bash
sudo nano /etc/systemd/system/teleman-worker.service
```

Add the following content:

```ini
[Unit]
Description=Teleman AI Queue Worker
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/var/www/teleman-ai
ExecStart=/usr/bin/php /var/www/teleman-ai/artisan queue:work --sleep=3 --tries=3 --max-time=3600
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable teleman-worker
sudo systemctl start teleman-worker
sudo systemctl status teleman-worker
```

**For Windows/Laragon:**

Use the provided PowerShell scripts in the `scripts` folder:

```powershell
# Start queue workers
.\scripts\start-queue-workers.ps1

# Stop queue workers
.\scripts\stop-queue-workers.ps1
```

Or run manually:

```bash
php artisan queue:work --tries=3
```

### 3. Configure SSL (Recommended)

**Using Let's Encrypt (Certbot):**

```bash
sudo apt install certbot python3-certbot-apache  # For Apache
# OR
sudo apt install certbot python3-certbot-nginx   # For Nginx

# Obtain and install certificate
sudo certbot --apache -d your-domain.com -d www.your-domain.com
# OR
sudo certbot --nginx -d your-domain.com -d www.your-domain.com

# Auto-renewal is usually configured automatically
sudo certbot renew --dry-run
```

Update `APP_URL` in `.env`:
```env
APP_URL=https://your-domain.com
```

### 4. First Login

Navigate to your domain and log in with the admin credentials you created during installation.

**Default demo credentials (if using test seeder):**
- Admin: `admin@mail.com` / `password`
- Customer: `customer@mail.com` / `password`
- Agent: `agent@mail.com` / `password`

**⚠️ Important**: Change default passwords immediately!

---

## Setting Up Queue Workers

Queue workers are essential for campaign execution. Choose one of the following methods:

### Method 1: Systemd Service (Linux - Recommended)

Already covered in [Post-Installation Configuration](#2-set-up-queue-workers).

Monitor workers:
```bash
sudo systemctl status teleman-worker
journalctl -u teleman-worker -f  # View logs
```

### Method 2: Supervisor (Linux - Alternative)

Install Supervisor:

```bash
sudo apt install supervisor
```

Create configuration:

```bash
sudo nano /etc/supervisor/conf.d/teleman-worker.conf
```

Add:

```ini
[program:teleman-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/teleman-ai/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=4
redirect_stderr=true
stdout_logfile=/var/www/teleman-ai/storage/logs/worker.log
stopwaitsecs=3600
```

Start Supervisor:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start teleman-worker:*
```

### Method 3: PowerShell Script (Windows)

Use the provided script:

```powershell
cd D:\laragon\www\teleman-ai
.\scripts\start-queue-workers.ps1
```

Keep the PowerShell window open, or set up as a Windows Service.

---

## Troubleshooting Installation

### Common Issues

**1. "500 Internal Server Error" after installation**

```bash
# Check file permissions
sudo chmod -R 775 storage bootstrap/cache
sudo chown -R www-data:www-data storage bootstrap/cache

# Clear cache
php artisan config:clear
php artisan cache:clear
php artisan view:clear

# Check logs
tail -f storage/logs/laravel.log
```

**2. "CSRF token mismatch"**

```bash
# Clear browser cookies
# Check APP_URL in .env matches your domain
# Ensure session driver is working

php artisan config:cache
```

**3. Database connection errors**

- Verify database credentials in `.env`
- Check MySQL/MariaDB is running: `sudo systemctl status mysql`
- Test connection: `mysql -u username -p database_name`
- Check firewall rules if database is remote

**4. Permission denied errors**

```bash
# Laravel needs write access to:
sudo chmod -R 775 storage
sudo chmod -R 775 bootstrap/cache
sudo chown -R www-data:www-data storage bootstrap/cache
```

**5. Composer dependencies issues**

```bash
# Update Composer
composer self-update

# Clear Composer cache
composer clear-cache

# Reinstall dependencies
rm -rf vendor
composer install
```

**6. NPM build failures**

```bash
# Clear NPM cache
npm cache clean --force

# Remove node_modules
rm -rf node_modules package-lock.json

# Reinstall
npm install
npm run build
```

**7. Queue workers not processing jobs**

```bash
# Check if workers are running
ps aux | grep queue:work

# Restart workers
sudo systemctl restart teleman-worker

# Check queue table
php artisan queue:failed
php artisan queue:retry all
```

### Checking System Status

```bash
# PHP version
php -v

# PHP extensions
php -m

# Laravel installation
php artisan about

# Database connection
php artisan tinker
>>> DB::connection()->getPdo();

# Queue status
php artisan queue:monitor

# Check logs
tail -f storage/logs/laravel.log
```

### Getting Help

If you encounter issues not covered here:

1. Check `storage/logs/laravel.log` for error details
2. Review web server error logs
3. Consult the [Troubleshooting Guide](TROUBLESHOOTING.md)
4. Check the [FAQ](FAQ.md)

---

## Next Steps

✅ Installation complete! Here's what to do next:

1. **Configure Twilio Integration**  
   Go to Settings → Twilio Configuration

2. **Set Up Your First Campaign**  
   Read the [Campaign Management Guide](features/CAMPAIGNS.md)

3. **Import Contacts**  
   Read the [Contact Management Guide](features/CONTACTS.md)

4. **Customize Theme** (Admin only)  
   Go to Settings → Theme Customization

5. **Create User Accounts**  
   Read the [User Management Guide](admin/USER_MANAGEMENT.md)

---

**Congratulations! Your Teleman AI installation is complete.** 🎉

For more information, visit the [Quick Start Guide](QUICK_START.md).
