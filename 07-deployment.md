# 07 - النشر والتشغيل (Deployment)

## 1. نظرة عامة على البنية التحتية

### 1.1 معمارية النشر
```
┌─────────────────────────────────────────────────────────┐
│                    معمارية النشر                         │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  المستخدمون                                              │
│  ├── 📱 تطبيق Android                                   │
│  └── 🌐 متصفح الويب                                     │
│          │                                               │
│          ▼                                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │                 Cloudflare                        │    │
│  │  ├── CDN (توزيع المحتوى)                         │    │
│  │  ├── DDoS Protection (حماية)                     │    │
│  │  ├── SSL/TLS (تشفير)                             │    │
│  │  └── WAF (جدار حماية)                            │    │
│  └─────────────────────────────────────────────────┘    │
│          │                                               │
│          ▼                                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Load Balancer                        │    │
│  └─────────────────────────────────────────────────┘    │
│          │                                               │
│          ▼                                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Application Servers                  │    │
│  │  ├── Server 1 (Node.js/PHP)                      │    │
│  │  ├── Server 2 (Node.js/PHP)                      │    │
│  │  └── Server 3 (Node.js/PHP)                      │    │
│  └─────────────────────────────────────────────────┘    │
│          │                                               │
│          ▼                                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Database Servers                     │    │
│  │  ├── MySQL Primary (ReadWrite)                   │    │
│  │  ├── MySQL Replica (ReadOnly)                    │    │
│  │  └── Redis (Cache & Sessions)                    │    │
│  └─────────────────────────────────────────────────┘    │
│          │                                               │
│          ▼                                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              Storage Servers                      │    │
│  │  ├── File Storage (Images, Documents)            │    │
│  │  └── Backup Storage                              │    │
│  └─────────────────────────────────────────────────┘    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 2. إعداد الخادم

### 2.1 مواصفات الخادم
```
┌─────────────────────────────────────────────────────────┐
│                   مواصفات الخادم                         │
├─────────────────────────────────────────────────────────┤
│  الخادم الرئيسي (Production):                            │
│  ├── CPU: 4 cores (Intel Xeon أو AMD EPYC)              │
│  ├── RAM: 8 GB                                           │
│  ├── Storage: 100 GB SSD                                 │
│  ├── Network: 1 Gbps                                     │
│  └── OS: Ubuntu 22.04 LTS                                │
│                                                          │
│  خادم قاعدة البيانات:                                    │
│  ├── CPU: 4 cores                                        │
│  ├── RAM: 16 GB                                          │
│  ├── Storage: 500 GB SSD                                 │
│  └── MySQL 8.0 / PostgreSQL 15                           │
│                                                          │
│  خادم التخزين المؤقت:                                    │
│  ├── CPU: 2 cores                                        │
│  ├── RAM: 4 GB                                           │
│  └── Redis 7.0                                           │
│                                                          │
│  الاستضافة الموصى بها:                                   │
│  ├── DigitalOcean: $40-80/شهر                            │
│  ├── Linode: $40-80/شهر                                  │
│  ├── Vultr: $40-80/شهر                                   │
│  └── AWS/GCP: حسب الاستخدام                              │
└─────────────────────────────────────────────────────────┘
```

### 2.2 تثبيت البرامج
```bash
# تحديث النظام
sudo apt update && sudo apt upgrade -y

# تثبيت Node.js 18 LTS
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# تثبيت PHP 8.2
sudo apt install -y php8.2 php8.2-fpm php8.2-mysql php8.2-curl php8.2-mbstring php8.2-xml php8.2-zip php8.2-gd php8.2-bcmath

# تثبيت MySQL 8.0
sudo apt install -y mysql-server

# تثبيت Redis
sudo apt install -y redis-server

# تثبيت Nginx
sudo apt install -y nginx

# تثبيت Composer (لـ PHP)
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# تثبيت PM2 (لـ Node.js)
sudo npm install -g pm2

# تثبيت Certbot (SSL)
sudo apt install -y certbot python3-certbot-nginx
```

---

## 3. إعداد الخادم (Nginx)

### 3.1 إعداد Nginx
```nginx
# /etc/nginx/sites-available/mersalmygoods.com.ye
server {
    listen 80;
    server_name mersalmygoods.com.ye www.mersalmygoods.com.ye;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name mersalmygoods.com.ye www.mersalmygoods.com.ye;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/mersalmygoods.com.ye/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mersalmygoods.com.ye/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: ws: wss: data: blob: 'unsafe-inline'; frame-ancestors 'self';" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Root Directory
    root /var/www/mersalmygoods.com.ye/public;
    index index.php index.html;

    # Logging
    access_log /var/log/nginx/mersalmygoods.com.ye.access.log;
    error_log /var/log/nginx/mersalmygoods.com.ye.error.log;

    # Gzip Compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml application/json application/javascript application/xml+rss application/atom+xml image/svg+xml;

    # Static Files
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff2|woff|ttf|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # Laravel/PHP
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_hide_header X-Powered-By;
    }

    # API Rate Limiting
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        try_files $uri $uri/ /index.php?$query_string;
    }

    # Deny .htaccess
    location ~ /\.ht {
        deny all;
    }

    # Deny access to sensitive files
    location ~* \.(env|log|yml|yaml|xml|json)$ {
        deny all;
    }
}

# Rate Limiting Zone
limit_req_zone $binary_remote_addr zone=api:10m rate=60r/m;
```

### 3.2 تفعيل الموقع
```bash
sudo ln -s /etc/nginx/sites-available/mersalmygoods.com.ye /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## 4. إعداد قاعدة البيانات

### 4.1 إنشاء قاعدة البيانات
```sql
-- إنشاء قاعدة البيانات
CREATE DATABASE my_goods_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- إنشاء مستخدم قاعدة البيانات
CREATE USER 'my_goods_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';

-- منح الصلاحيات
GRANT ALL PRIVILEGES ON my_goods_db.* TO 'my_goods_user'@'localhost';
FLUSH PRIVILEGES;
```

### 4.2 تشغيل الترحيلات
```bash
# Laravel
php artisan migrate
php artisan db:seed

# Node.js
npx prisma migrate deploy
npx prisma db seed
```

---

## 5. إعداد التطبيق

### 5.1 Laravel Backend
```bash
# استنساخ المشروع
cd /var/www
git clone https://github.com/your-repo/my-goods-backend.git
cd my-goods-backend

# تثبيت التبعيات
composer install --no-dev --optimize-autoloader

# إعداد البيئة
cp .env.example .env
php artisan key:generate

# تعديل .env
APP_NAME="بضاعتي"
APP_ENV=production
APP_KEY=base64:...
APP_DEBUG=false
APP_URL=https://mersalmygoods.com.ye

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=my_goods_db
DB_USERNAME=my_goods_user
DB_PASSWORD=StrongPassword123!

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_DRIVER=redis

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=my.goods.ye@gmail.com
MAIL_PASSWORD=your-app-password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=my.goods.ye@gmail.com
MAIL_FROM_NAME="${APP_NAME}"

# تشغيل الأوامر
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan storage:link

# تعيين الصلاحيات
sudo chown -R www-data:www-data /var/www/mersalmygoods.com.ye
sudo chmod -R 755 /var/www/mersalmygoods.com.ye/storage
sudo chmod -R 755 /var/www/mersalmygoods.com.ye/bootstrap/cache
```

### 5.2 Node.js Backend
```bash
# استنساخ المشروع
cd /var/www
git clone https://github.com/your-repo/my-goods-api.git
cd my-goods-api

# تثبيت التبعيات
npm install --production

# إعداد البيئة
cp .env.example .env

# تعديل .env
NODE_ENV=production
PORT=3000
APP_NAME="بضاعتي"
APP_URL=https://mersalmygoods.com.ye

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=my_goods_db
DB_USER=my_goods_user
DB_PASS=StrongPassword123!

REDIS_HOST=127.0.0.1
REDIS_PORT=6379

JWT_SECRET=your-jwt-secret
JWT_EXPIRES_IN=7d

# تشغيل مع PM2
pm2 start ecosystem.config.js --env production
pm2 save
pm2 startup
```

---

## 6. SSL/TLS

### 6.1 تثبيت SSL
```bash
# تثبيت Certbot
sudo apt install -y certbot python3-certbot-nginx

# الحصول على شهادة SSL
sudo certbot --nginx -d mersalmygoods.com.ye -d www.mersalmygoods.com.ye

# تجديد تلقائي
sudo certbot renew --dry-run

# إضافة تجديد تلقائي
echo "0 0,12 * * * root python3 -c 'import random; import time; time.sleep(random.random() * 3600)' && certbot renew -q" | sudo tee -a /etc/crontab > /dev/null
```

---

## 7. النسخ الاحتياطي

### 7.1 سكريبت النسخ الاحتياطي
```bash
#!/bin/bash
# /var/scripts/backup.sh

# متغيرات
BACKUP_DIR="/var/backups/my_goods"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="my_goods_db"
DB_USER="my_goods_user"
DB_PASS="StrongPassword123!"
APP_DIR="/var/www/mersalmygoods.com.ye"

# إنشاء مجلد النسخة الاحتياطية
mkdir -p $BACKUP_DIR/$DATE

# نسخة احتياطية لقاعدة البيانات
mysqldump -u $DB_USER -p$DB_PASS $DB_NAME | gzip > $BACKUP_DIR/$DATE/database_$DATE.sql.gz

# نسخة احتياطية للملفات
tar -czf $BACKUP_DIR/$DATE/files_$DATE.tar.gz -C $APP_DIR storage

# حذف النسخ القديمة (أكثر من 7 أيام)
find $BACKUP_DIR -type d -mtime +7 -exec rm -rf {} +

echo "Backup completed: $DATE"
```

### 7.2 جدولة النسخ الاحتياطي
```bash
# إضافة إلى crontab
crontab -e

# نسخة احتياطية يومية الساعة 2:00 صباحاً
0 2 * * * /var/scripts/backup.sh

# نسخة احتياطية أسبوعية يوم الأحد الساعة 3:00 صباحاً
0 3 * * 0 /var/scripts/backup.sh --weekly
```

---

## 8. المراقبة

### 8.1 إعداد المراقبة
```bash
# تثبيت Netdata (مراقبة الخادم)
bash <(curl -Ss https://my-netdata.io/kickstart.sh)

# تثبيت New Relic (مراقبة التطبيق)
# تابع التعليمات على newrelic.com

# تثبيت Uptime Robot (مراقبة الavailability)
# سجل على uptimerobot.com وأضف المراقبة
```

### 8.2 سكريبت المراقبة
```bash
#!/bin/bash
# /var/scripts/monitor.sh

# التحقق من حالة الخدمات
services=("nginx" "mysql" "redis" "php8.2-fpm")

for service in "${services[@]}"; do
    if ! systemctl is-active --quiet $service; then
        echo "ALERT: $service is not running!"
        # إرسال إشعار
        curl -X POST "https://api.telegram.org/botYOUR_TOKEN/sendMessage" \
            -d "chat_id=YOUR_CHAT_ID&text=ALERT: $service is not running on $(hostname)"
    fi
done

# التحقق من مساحة القرص
disk_usage=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $disk_usage -gt 80 ]; then
    echo "WARNING: Disk usage is above 80%"
fi

# التحقق من استخدام الذاكرة
mem_usage=$(free | awk '/Mem:/ {printf "%.0f", $3/$2 * 100}')
if [ $mem_usage -gt 90 ]; then
    echo "WARNING: Memory usage is above 90%"
fi
```

---

## 9. CI/CD Pipeline

### 9.1 GitHub Actions
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
      - name: Install Dependencies
        run: composer install --no-progress --prefer-dist
      - name: Run Tests
        run: php artisan test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Server
        uses: appleboy/ssh-action@v0.1.5
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /var/www/mersalmygoods.com.ye
            git pull origin main
            composer install --no-dev --optimize-autoloader
            php artisan migrate --force
            php artisan config:cache
            php artisan route:cache
            php artisan view:cache
            sudo systemctl restart php8.2-fpm
            sudo systemctl restart nginx
```

---

## 10. تشغيل تطبيق Android

### 10.1 بناء التطبيق
```bash
# تنظيف المشروع
./gradlew clean

# بناء APK للإنتاج
./gradlew assembleRelease

# بناء AAB للـ Play Store
./gradlew bundleRelease
```

### 10.2 إعدادات الإصدار
```gradle
// app/build.gradle
android {
    compileSdk 34
    
    defaultConfig {
        applicationId "com.my_goods.my_goods_customer"
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0.0"
    }
    
    signingConfigs {
        release {
            storeFile file("keystore.jks")
            storePassword System.getenv("KEYSTORE_PASSWORD")
            keyAlias System.getenv("KEY_ALIAS")
            keyPassword System.getenv("KEY_PASSWORD")
        }
    }
    
    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
    }
}
```

### 10.3 رفع على Play Store
```
1. إنشاء حساب مطور على Google Play Console
2. دفع رسوم التسجيل ($25)
3. إنشاء تطبيق جديد
4. رفع APK/AAB
5. إضافة screenshots و descriptions
6. تحديد التسعير والتوفر
7. إرسال للمراجعة
```

---

## 11. ملخص النشر

### 11.1 قائمة المهام
```
□ إعداد الخادم (Ubuntu 22.04)
□ تثبيت البرامج المطلوبة
□ إعداد قاعدة البيانات
□ إعداد Nginx
□ تثبيت SSL
□ نشر Backend
□ إعداد النسخ الاحتياطي
□ إعداد المراقبة
□ بناء تطبيق Android
□ رفع على Play Store
□ اختبار جميع الوظائف
□ مراقبة الأداء
```

### 11.2 التكاليف الشهرية
```
├── استضافة الخادم: $40-80
├── Domain: $10-15/سنة
├── SSL: مجاني (Let's Encrypt)
├── CDN: مجاني (Cloudflare)
├── مراقبة: مجاني (Uptime Robot)
├── رسوم Play Store: $25 (مرة واحدة)
└── المجموع: ~$50-100/شهر
```
