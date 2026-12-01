# راهنمای جامع استقرار، نصب هوشمند و مدیریت پیام‌رسان HUB
**دامنه هدف (مثال):** `https://example.ir`  
**نسخه سیستم نصب:** Intelligent & Portable Host Installer v2.1  
**سازگاری:** cPanel، DirectAdmin، Plesk، سرورهای ابری (Ubuntu/Debian/AlmaLinux)، وب‌سرورهای Apache، LiteSpeed و Nginx

---

## ۱. مشخصات بسته‌های آماده استقرار و چک‌سام‌های رسمی (SHA-256)

دو بسته فشرده ZIP در ریشه پروژه و پوشه `release_packages/` قرار دارند که برای استقرار تولیدی آماده شده‌اند. کلیه فایل‌های داخل بسته‌ها با متادیتای مجوزهای یونیکس استاندارد (Unix attributes: 0700 برای پوشه‌های خصوصی، 0600 برای فایل‌های خصوصی و 0644/0755 برای فایل‌ها و پوشه‌های وب عمومی) بسته‌بندی شده‌اند تا استخراج روی هاست لینوکسی بدون اتکا به umask انجام شود:

| نام بسته | نوع محتوا | حجم دقیق | مسیر استخراج در سرور | چک‌سام یکتای SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **`public_html.zip`** | فایل‌های فرانت‌اند کامپایل‌شده (SPA)، اسکریپت‌های وب عمومی (`install.php`، `installer.js` مستقل و سازگار با CSP، ورودی `api/index.php`) و `.htaccess` | 2,787,762 bytes (2.66 MB) | مستقیماً داخل ریشه وب عمومی (`public_html` در cPanel/DirectAdmin/CyberPanel یا `httpdocs` در Plesk) | `6FFCDC779DCCD1025DEE8F56B4D23319766F50CC3619B47F345A044AA52359CD` |
| **`hub_private.zip`** | فایل‌های خصوصی بک‌اند (`hub_app`)، سرویس‌های رمزنگاری، آداپتورهای هاست، مایگریشن‌ها و دایرکتوری امن داده‌ها (`hub_storage`) | 152,311 bytes (148.74 KB) | مستقیماً در شاخه اصلی اکانت کاربر (`/home/<user>/` - خارج از دید وب) | `ECBEC1E6A9F3CEF99AFBE5435F8971C98C30BC2AA7D15529531A24B35402318C` |

> 🔒 **نکته امنیتی حیاتی:** هیچ فایل حساس، کلید (`master.key`)، توکن یا تنظیمی (`config.local.php`) درون بسته‌های زیپ وجود ندارد. این موارد منحصراً هنگام اجرای نصب‌کننده در همان سرور و با الگوریتم استاندارد رمزنگاری احرازشده AES-256-GCM و توابع امن CSPRNG تولید می‌شوند. هیچ فایل تست، داده موک یا کلید توسعه‌ای در بسته‌های نهایی گنجانده نشده است.

---

## ۲. معماری ماژولار آداپتورها و ساختار دایرکتوری‌ها روی هاست‌های گوناگون

نصب‌کننده نسخه ۲.۱ از الگوی معماری Adapter Pattern استفاده می‌کند (`HubApp\Core\Adapters\PanelAdapterInterface`) و به صورت هوشمند و بدون داشتن مسیر هاردکدشده، کنترل‌پنل و ساختار دایرکتوری سرور را تشخیص می‌دهد:

### فهرست آداپتورهای اختصاصی:
1. **`CPanelAdapter`**: مدیریت هاست‌های cPanel، شناسایی خودکار ساختار `/home/<user>/public_html`، تعیین پیشوند دیتابیس `user_` و بررسی وضعیت UAPI.
2. **`DirectAdminAdapter`**: مدیریت هاست‌های DirectAdmin، پشتیبانی از هر دو مسیر ریشه دامنه (`/home/<user>/domains/<domain>/public_html`) و ریشه اکانت (`/home/<user>/`) و پیشوند دیتابیس `user_`.
3. **`CyberPanelAdapter`**: مدیریت هاست‌های مبتنی بر سایبرپنل و وب‌سرور LiteSpeed / OpenLiteSpeed با ساختار `/home/<domain>/public_html`.
4. **`PleskAdapter`**: مدیریت هاست‌های Plesk با ساختار `/var/www/vhosts/<domain>/httpdocs`.
5. **`LocalAdapter`**: شبیه‌سازی و پشتیبانی کامل محیط‌های محلی و توسعه (Windows، Laragon، XAMPP، PHP Built-in Server).
6. **`GenericAdapter`**: فال‌بک امن و استاندارد برای سرورهای ابری لینوکس (Ubuntu, Debian, AlmaLinux, Docker, VPS).

### الف) ساختار روی هاست cPanel
```text
/home/<cpanel_user>/
├── hub_app/                    <-- هسته خصوصی بک‌اند (محافظت‌شده با htaccess و مجوز 0700)
│   ├── bin/
│   ├── config/
│   │   ├── config.example.php
│   │   └── config.local.php    <-- ایجاد خودکار در فرایند نصب (chmod 0600)
│   ├── database/migrations/
│   │   └── 001_initial_schema.sql
│   ├── src/
│   │   ├── Core/               <-- موتور هسته، آداپتورها، روتینگ و رمزنگاری
│   │   └── Services/           <-- سرویس‌های چت، پیام، رسانه و پاکسازی
│   └── .htaccess               (Require all denied)
├── hub_storage/                <-- فضای اختصاصی داده‌ها (مجوز 0700)
│   ├── keys/                   <-- کلید اصلی master.key (chmod 0600)
│   ├── media/                  <-- مدیاهای رمزنگاری‌شده چت‌ها
│   ├── thumbs/                 <-- پیش‌نمایش‌های رمزنگاری‌شده
│   ├── tmp_uploads/            <-- قطعات موقت آپلود
│   ├── logs/                   <-- لاگ‌های سیستم
│   ├── installed.lock          <-- قفل دائمی پس از اتمام نصب
│   └── .htaccess               (Require all denied)
└── public_html/                <-- پوشه عمومی وب (Document Root)
    ├── api/
    │   ├── index.php           <-- نقطه ورودی API
    │   └── .htaccess
    ├── assets/                 <-- فونت‌ها، CSS و JS کامپایل‌شده
    ├── icons/                  <-- آیکون‌های PWA
    ├── index.html              <-- صفحه لندینگ و اپلیکیشن
    ├── install.php             <-- نصب‌کننده هوشمند تحت وب
    ├── installer.js            <-- منطق تعاملی نصب‌کننده (سازگار با CSP بدون اسکریپت اینلاین)
    ├── manifest.webmanifest
    ├── sw.js
    └── .htaccess               (روتینگ SPA، اعمال هدرهای امنیتی و مسدودسازی فایل‌های حساس)
```

---

## ۳. مراحل گام‌به‌گام نصب با «نصب‌کننده هوشمند تحت وب» (`install.php`)

این روش سریع‌ترین، امن‌ترین و توصیه‌شده‌ترین روش نصب برای تمامی هاست‌های اشتراکی بدون نیاز به SSH یا خط فرمان است.

### مرحله ۱: ایجاد دیتابیس MySQL در کنترل‌پنل هاست
به دلیل سیاست‌های امنیتی هاست‌های اشتراکی، امکان ساخت مستقیم دیتابیس از طریق کاربر محدود وب وجود ندارد و این مرحله باید در کنترل‌پنل انجام شود:

* **در cPanel:**
  1. وارد بخش **MySQL Databases** شوید.
  2. در بخش Create New Database یک دیتابیس بسازید (مثال: `user_hubdb`).
  3. در بخش Add New User یک کاربر با رمز عبور قوی تعریف کنید (مثال: `user_hubusr`).
  4. در بخش Add User To Database کاربر را انتخاب کرده، دیتابیس را برگزینید و روی Add کلیک کنید؛ سپس تیک **ALL PRIVILEGES** را بزنید و ذخیره کنید.
* **در DirectAdmin:**
  1. وارد **MySQL Management** شوید.
  2. روی **Create New Database** کلیک کنید و نام دیتابیس، نام کاربر و رمز را مشخص و ذخیره کنید.
* **در Plesk:**
  1. وارد منوی **Databases** شوید و یک دیتابیس به همراه کاربر جدید ایجاد نمایید.

---

### مرحله ۲: بارگذاری و استخراج فایل‌ها
1. وارد **File Manager** هاست خود شوید.
2. به **شاخه اصلی اکانت** (یک سطح بالاتر از `public_html`) بروید:
   * فایل **`hub_private.zip`** را آپلود و **Extract** کنید. (پوشه‌های `hub_app` و `hub_storage` با مجوزهای 0700 ایجاد می‌شوند).
3. وارد پوشه **`public_html`** (یا `httpdocs` در پلسک) شوید:
   * فایل **`public_html.zip`** را آپلود و **Extract** کنید. (`install.php`، `installer.js`، `index.html`، `.htaccess` و سایر فایل‌ها مستقر می‌شوند).

---

### مرحله ۳: اجرای نصب‌کننده هوشمند (`install.php`)
1. آدرس زیر را در مرورگر باز کنید:
   ```text
   https://example.ir/install.php
   ```

2. **گام ۱ - دروازه امنیتی (احراز هویت با Setup Token):**
   * برای جلوگیری از مداخله دیگران در اینترنت، اسکریپت یک توکن تصادفی ۳۲ کاراکتری در مسیر خصوصی زیر می‌سازد:
     ```text
     hub_storage/setup_token.txt
     ```
   * در File Manager فایل مذکور را باز کرده، رشته توکن را کپی کنید و در کادر نصب‌کننده وارد نمایید.
   * *محافظت بروت‌فورس:* در صورت ۵ بار تلاش اشتباه، دسترسی به مدت ۶۰ ثانیه به طور خودکار مسدود می‌شود.
   * *قفل پیش‌نصب:* در صورتی که سیستم از قبل نصب و قفل شده باشد، توکن جدید به هیچ وجه تولید نخواهد شد.

3. **گام ۲ - شناسایی و عیب‌یابی هوشمند محیط سرور:**
   * سیستم به صورت زنده موارد زیر را می‌آزماید:
     - سیستم‌عامل سرور، نوع وب‌سرور (Apache / LiteSpeed / Nginx) و کنترل‌پنل.
     - نسخه PHP (حداقل ۸.۳).
     - افزونه‌های ضروری (`pdo`, `pdo_mysql`, `openssl`, `mbstring`, `json`, `fileinfo`, `ctype`).
     - آزمایش عملیات رمزنگاری احرازشده استاندارد AES-256-GCM (رمزگذاری، رمزگشایی و رد پیام دست‌کاری‌شده بدون ادعای شتاب‌دهی سخت‌افزاری).
     - آزمایش عملیات هش گذرواژه‌ها با Argon2id استاندارد.
     - بررسی منبع آنتروپی CSPRNG.
     - بررسی سطح دسترسی واقعی و پویای فایل‌ها و پوشه‌ها.
     - فضای خالی دیسک و محدودیت‌های PHP (`memory_limit`, `upload_max_filesize`, `open_basedir`).
   * در صورت وجود هرگونه مشکل، راهنمای دقیق فارسی برای رفع آن نمایش داده می‌شود. پس از تأیید، روی دکمه «مرحله بعدی» کلیک کنید.

4. **گام ۳ - تنظیمات دیتابیس و دامنه:**
   * نام دیتابیس، نام کاربر و رمز عبور دیتابیس را که در مرحله ۱ ساختید وارد کنید.
   * روی دکمه **«آزمایش اتصال به دیتابیس»** کلیک کنید. نصب‌کننده در جا نسخه دیتابیس (MySQL >= 8.0 یا MariaDB >= 10.4)، موتور InnoDB و مجوزهای جدول را تست می‌کند. نسخه کمتر از حداقل بلافاصله FAIL شده و اجازه پیشروی نمی‌دهد.
   * دامنه وب‌سایت به طور خودکار شناسایی می‌شود؛ در صورت نیاز آن را ویرایش کنید و روی «ادامه» کلیک کنید.

5. **گام ۴ - ساخت حساب مدیر اول:**
   * نام کاربری دلخواه (۳ تا ۳۲ حرف انگلیسی یا عدد) و رمز عبور مدیر (حداقل ۸ کاراکتر) را وارد نمایید.

6. **گام ۵ - اجرای خودکار، اتمیک و مقاوم در برابر قطع عملیات:**
   * روی **«شروع عملیات خودکار نصب»** کلیک کنید:
     1. آماده‌سازی پوشه‌های خصوصی و فایل‌های امنیتی `.htaccess`.
     2. تولید کلید اصلی رمزنگاری ۲۵۶ بیتی (Master Key) با الگوریتم CSPRNG و مجوز 0600.
     3. تولید فایل تنظیمات `config.local.php` با مجوز 0600.
     4. اجرای خودکار مایگریشن‌ها (`001_initial_schema.sql`) با مقاومت در برابر قطع DDL و بررسی وجود کلیدهای خارجی بدون اتکا به رول‌بک DDL در مای‌اس‌کیوال.
     5. ساخت حساب مدیر و گفتگوی اختصاصی Saved Messages و چت‌ممبرز با اتصال مستقیم PDO و پشتیبانی از بازیابی در صورت قطع بعد از Commit.
     6. ایجاد قفل دائمی `installed.lock`، حذف توکن موقت `setup_token.txt` و غیرفعال‌سازی ورودی‌های راه‌اندازی.

7. **گام ۶ - گزارش نهایی و خودتخریبی نصب‌کننده:**
   * جدول گزارش جامع با مقادیر استخراج‌شده واقعی از فایل‌سیستم نمایش داده می‌شود.
   * روی دکمه قرمز **«حذف فایل install.php از روی هاست»** کلیک کنید تا فایل‌های `install.php` و `installer.js` از سرور حذف شوند.
   * روی **«ورود به پیام‌رسان HUB»** کلیک کنید!

---

## ۴. روش جایگزین: نصب امن از طریق خط فرمان (CLI)

برای جلوگیری از ثبت رمز عبور دیتابیس و رمز مدیر در تاریخچه شل (Shell History) و لیست فرایندهای سیستم (`ps aux` / `/proc`), متغیرهای محیطی امن تعبیه شده‌اند:

### ۱. تنظیم متغیرهای محیطی امن (بدون ثبت در تاریخچه شل و بدون نمایش روی صفحه):
```bash
# دریافت گذرواژه‌ها به صورت محرمانه بدون ذخیره در تاریخچه شل
read -s -p "Enter Database Password: " HUB_DB_PASS && echo && export HUB_DB_PASS
read -s -p "Enter Initial Admin Password: " HUB_ADMIN_PASS && echo && export HUB_ADMIN_PASS
```

### ۲. اجرای دستور نصب خودکار:
```bash
/opt/alt/php83/usr/bin/php /home/<user>/public_html/install.php --auto \
  --db-host=127.0.0.1 \
  --db-port=3306 \
  --db-name=user_hubdb \
  --db-user=user_hubusr \
  --admin-user=admin \
  --app-domain=https://example.ir
```

### ۳. پاکسازی متغیرهای محیطی:
```bash
unset HUB_DB_PASS HUB_ADMIN_PASS
```

---

## ۵. راهنمای پیکربندی وب‌سرور Nginx

وب‌سرور Nginx فایل‌های `.htaccess` آپاچی را پردازش نمی‌کند. بنابراین اگر وب‌سرور اصلی سرور شما Nginx مستقل (بدون پروکسی Apache) است، پیکربندی زیر را درون بلوک `server { ... }` مربوط به دامنه `example.ir` قرار دهید:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.ir www.example.ir;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name example.ir www.example.ir;

    root /home/user/public_html;
    index index.html index.php;

    # SSL Certificates
    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    # Security Headers
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' blob: data:; font-src 'self'; connect-src 'self'; frame-ancestors 'none';" always;

    # مسدودسازی دسترسی مستقیم به پوشه‌های خصوصی در صورت قرارگیری در ریشه وب
    location ~ ^/(hub_app|hub_storage) {
        deny all;
        return 404;
    }

    # مسدودسازی فایل‌های پنهان (.git, .env, .htaccess و غیره)
    location ~ /\.(?!well-known) {
        deny all;
        return 404;
    }

    # مسیریابی درخواست‌های API بک‌اند
    location /api/ {
        try_files $uri $uri/ /api/index.php?$query_string;
    }

    # پردازش کدهای PHP از طریق FastCGI
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock; # یا 127.0.0.1:9000 بر اساس تنظیمات سرور
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # مسیریابی SPA فرانت‌اند پیام‌رسان HUB
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

> ⚠️ **هشدار امنیتی Nginx:** در صورت استفاده از Nginx، چنانچه پوشه‌های `hub_app` یا `hub_storage` داخل `public_html` قرار گیرند و بلاک `deny all` در کانفیگ سرور درج نشده باشد، نصب‌کننده هوشمند وضعیت را **FAIL** (مسدود) اعلام می‌کند تا از افشای احتمالی فایل‌های محرمانه جلوگیری شود. انتقال پوشه‌های خصوصی به بیرون از ریشه وب بهترین و مطمئن‌ترین راهکار است.

---

## ۶. نتایج آزمون‌های واقعی و اعتبارسنجی سناریوها (Test Verification Record)

مجموعه آزمون‌های خودکار نصب‌کننده در محیط محلی با PHP 8.3 و دیتابیس ایزوله MySQL 8.4 اجرا گردیده و کلیه ۴۳ سناریوی حیاتی زیر با موفقیت کامل ۱۰۰٪ تأیید شدند:

```text
[Suite] HUB Intelligent & Portable Installer Verification (v2.1 - 43 Scenarios)
  [PASS] Scenario 1: Environment diagnostics passes on PHP 8.3 and HostDetector resolves paths
  [PASS] Scenario 2: Missing required PHP extension fails diagnostics and gives actionable solution
  [PASS] Scenario 3: Incompatible PHP version fails diagnostics and blocks progress
  [PASS] Scenario 4: Invalid database connection fails and sanitizes passwords in errors
  [PASS] Scenario 5: Non-writable storage directory is detected and reported as fail
  [PASS] Scenario 6: Master key generation succeeds exclusively and fails safely on bad path
  [PASS] Scenario 7: Migration failure stops execution and does not register in schema_migrations
  [PASS] Scenario 8: Partial install recovery detects existing state and resumes without destroying master.key or failing on existing admin
  [PASS] Scenario 9: isLocked returns true after locking and prevents re-installation
  [PASS] Scenario 10: Concurrency lock file rejects simultaneous install requests
  [PASS] Scenario 11: deleteInstaller safely unlinks file or falls back to 403 exit stub and handles failure
  [PASS] Scenario 12: lockInstallation throws on failure and deleteSetupToken removes token on success
  [PASS] Scenario 13: verifySensitiveFilesSecurity confirms .htaccess denial on storage and app
  [PASS] Scenario 14: Full end-to-end automated installation on isolated MySQL with admin bootstrap
  [PASS] Scenario 15: Modular control panel adapters correctly detect paths, db defaults, and guidance
  [PASS] Scenario 16: max_execution_time under 30s triggers warning and actionable guidance
  [PASS] Scenario 17: deactivateBootstrapEndpoints removes or stubs bootstrap_admin.php
  [PASS] Scenario 18: buildInstallationReport generates all 11 Section 7 requirements without leaking secrets
  [PASS] Scenario 19: writeConfig sets cookie_secure=false for local/HTTP and true for HTTPS production
  [PASS] Scenario 20: Installer deletion failure triggers critical warning and does not declare unqualified success
  [PASS] Scenario 21: CSP and Script-Src enforcement eliminates inline JS and inline event handlers
  [PASS] Scenario 22: setup_token deletion failure flags critical warning and locked state prevents token regeneration
  [PASS] Scenario 23: Migration interruption after table or FK creation recovers safely without PDO DDL rollback reliance
  [PASS] Scenario 24: Resumption after admin DB commit but failed bootstrap_admin.lock verifies admin invariants and recovers
  [PASS] Scenario 25: Incompatible database version rejects MySQL < 8.0 and MariaDB < 10.4
  [PASS] Scenario 26: Private directories inside Document Root fails on Nginx and warns with .htaccess on Apache
  [PASS] Scenario 27: Symlink detection in private directories canonicalizes paths with realpath
  [PASS] Scenario 28: Filesystem permissions audit extracts real filesystem mode and flags insecure permissions
  [PASS] Scenario 29: Multi-webserver deployment profiles identify server and produce accurate config guidance
  [PASS] Scenario 30: Concurrency lock file precision blocks simultaneous install requests and recovers cleanly
  [PASS] Scenario 31: CLI password argument prohibition prevents process list and history leaks
  [PASS] Scenario 32: Real browser CSP header and UI action verification eliminates inline execution risk
  [PASS] Scenario 33: Sensitive file permission failure blocks installation
  [PASS] Scenario 34: Installation with secure permissions succeeds (PASS issued strictly on verified filesystem state)
  [PASS] Scenario 35: Migration execution creates all required core tables and foreign keys with verified relational structure
  [PASS] Scenario 36: Resuming after interrupted migration recovers without broken structure
  [PASS] Scenario 37: Duplicate foreign key is ignored only if verified structure matches, and rejected with collision error if structure differs
  [PASS] Scenario 38: Session security enforces strict mode, HttpOnly, secure flags on HTTPS, and regenerates ID upon token verification
  [PASS] Scenario 39: Failure to create installed.lock or delete setup_token fails security completion
  [PASS] Scenario 40: Post-install permanently blocks re-installation, token regeneration, and public admin creation fail-closed
  [PASS] Scenario 41: Public directory with insecure write permissions (0777) fails POSIX audit and halts installation, while 0755/0750 succeed
  [PASS] Scenario 42: Session ID regeneration failure in install.php aborts authentication, leaves hub_installer_auth unset, and returns secure error
  [PASS] Scenario 43: Anonymous delete_self with valid CSRF is rejected (HTTP 403) and preserves files, while authenticated session deletes installer
========================================
Installer Tests: 43 passed, 0 failed
========================================
```

همچنین آزمون‌های رگرسیون فازهای پیشین سیستم (فازهای ۱ تا ۴) در محیط آزمایش اجرا شده و پاس شدند:
```text
Phase 1+2+3+4 Regression Tests: 63 passed, 0 failed
========================================
Total Verified Tests (Installer + Regression): 106 passed, 0 failed
========================================
```

---

## ۷. عیب‌یابی خطاهای متداول (Troubleshooting)

### ۱. خطای «Missing required extension pdo_mysql» یا «openssl»
* **علت:** ماژول‌های PHP در کنترل‌پنل فعال نیستند.
* **راهکار:** در cPanel به بخش **Select PHP Version** (یا MultiPHP Manager) بروید. در برگه **Extensions**، افزونه‌های `pdo_mysql`, `openssl`, `mbstring`, `fileinfo`, `ctype`, `gd` را تیک بزنید.

### ۲. خطای «Access denied for user to database»
* **علت:** نام کاربری یا رمز اشتباه است، یا در cPanel کاربر به دیتابیس متصل نشده است.
* **راهکار:** در بخش MySQL Databases بررسی کنید که نام کاربری شامل پیشوند هاست باشد (مثلاً `username_hubusr`) و در بخش Add User to Database حتماً مجوز **ALL PRIVILEGES** ذخیره شده باشد.

### ۳. خطای «INCOMPATIBLE_DB_VERSION»
* **علت:** نسخه سرور دیتابیس کمتر از MySQL 8.0 یا MariaDB 10.4 است.
* **راهکار:** پیام‌رسان HUB برای امنیت و توابع مدرن JSON و بررسی قیود، نیازمند دیتابیس مدرن است. در هاست خود نسخه MariaDB/MySQL را ارتقا دهید.

### ۴. خطای «Another installation process is currently in progress»
* **علت:** دو برگه نصب همزمان باز شده‌اند یا نصب قبلی در ثانیه گذشته در حال اجرا بوده است.
* **راهکار:** چند ثانیه صبر کنید یا در پوشه `hub_storage` فایل موقت `install_in_progress.lock` را حذف نمایید.

### ۵. خطای «open_basedir restriction in effect»
* **علت:** هاست اشتراکی اجازه دسترسی به پوشه‌های خارج از `public_html` را مسدود کرده است.
* **راهکار:** در پنل هاست یا از طریق تیکت پشتیبانی، درخواست دهید مسیر ریشه اکانت `/home/<user>/` به مقدار `open_basedir` افزوده شود.

---

## ۸. فهرست محدودیت‌ها و اقدامات دستی اجتناب‌ناپذیر

1. **ساخت اولیه دیتابیس و کاربر MySQL در کنترل‌پنل هاست:**
   * هاست‌های اشتراکی به اسکریپت‌های وب دسترسی ساخت دیتابیس نمی‌دهند؛ بنابراین دیتابیس و کاربر باید یک‌بار در کنترل‌پنل هاست تعریف شوند.
2. **خواندن و کپی توکن امنیتی اولیه (`setup_token.txt`):**
   * جهت تضمین ۱۰۰٪ امنیت و اثبات مالکیت هاست، کاربر باید یک‌بار فایل توکن را در File Manager مشاهده و کپی کند تا فرد ناشناس دیگری نتواند نصب‌کننده را تصاحب کند.
3. **تنظیم نسخه PHP روی 8.3 در پنل هاست در صورت قدیمی بودن نسخه پیش‌فرض سرور.**
4. **اعمال کانفیگ Nginx در صورت استفاده از وب‌سرور Nginx اختصاصی بدون آپاچی.**

---

## ۹. شخصی‌سازی اطلاعات پشتیبانی و تماس در سورس کد پیش از دیپلوی

در بخش تنظیمات رابط کاربری پیام‌رسان، پنجره **پشتیبانی و تماس (Support & Contact)** با مقادیر نمونه تنظیم شده است تا بتوانید پیش از استقرار، راه‌های ارتباطی خودتان را جایگزین کنید:

1. **مسیر فایل و خطوط مربوطه در سورس کد:**
   - فایل: `src/components/settingsDrawer.ts` (حدود خطوط **۷۳۵ تا ۷۷۹**)
   - آیدی شبکه اجتماعی / تلگرام: مقادیر `@your_support_handle` و لینک `https://t.me/your_support_handle` (خطوط **۷۴۳ تا ۷۵۱**) را با آیدی و لینک دلخواه خود جایگزین کنید.
   - ایمیل پشتیبانی: مقدار `support@example.ir` (خطوط **۷۶۶ تا ۷۷۴**) را به آدرس ایمیل پشتیبانی خود تغییر دهید.
2. **ساخت مجدد بسته‌ها پس از ویرایش:**
   - اگر این مقادیر را در سورس ویرایش کردید، برای اعمال تغییرات در بسته نهایی `public_html.zip` دستورات زیر را در ریشه پروژه اجرا کنید:
   ```bash
   npm run build
   python scripts/package_production.py
   ```
3. **نکته درباره دامنه و تنظیمات پیش‌فرض:**
   - نصب‌کننده (`install.php`) هنگام اجرا روی هاست، دامنه واقعی سایت را به صورت خودکار از `HTTP_HOST` تشخیص می‌دهد؛ اما اگر قصد دارید مقادیر fallback پیش‌فرض (`https://example.ir`) را نیز در سورس تغییر دهید، می‌توانید فایل‌های `backend/hub_app/config/config.example.php` (خطوط **۲۱ و ۲۲**)، `backend/hub_app/src/Core/Installer.php` (خط **۱۱۰۲**) و `backend/public_html/install.php` را ویرایش کرده و سپس بسته بسازید.
