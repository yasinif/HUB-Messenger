# HUB Messenger — Production Deployment Release (v2.1)

A fast, modern Telegram-style web & PWA messaging application with end-to-end server-side storage encryption (`AES-256-GCM`), `Argon2id` authentication, and the **HUB Intelligent & Portable Host Installer (v2.1)** for shared hosting (`cPanel`, `DirectAdmin`, `CyberPanel`, `Plesk`) and Cloud/VPS servers (`Apache`, `LiteSpeed`, `Nginx`).

> 🇮🇷 **راهنمای کامل نصب و استقرار به زبان فارسی:** [DEPLOYMENT_GUIDE_FA.md](./DEPLOYMENT_GUIDE_FA.md)

---

## 📦 Release Packages & Checksums (SHA-256)

This repository contains the sanitized, ready-to-deploy production release packages. **No secrets, encryption keys, tokens, or local configuration files are included**—all cryptographic keys (`master.key`) and runtime configurations (`config.local.php`) are generated securely on your target server during installation.

| File | Description | Size | Extract Target on Server | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **`public_html.zip`** | Compiled SPA frontend, PWA assets, API entrypoint (`api/index.php`), `.htaccess`, and web installer (`install.php`, `installer.js`) | `2,787,762` bytes (`2.66 MB`) | Web root (`public_html/` or `httpdocs/`) | `6FFCDC779DCCD1025DEE8F56B4D23319766F50CC3619B47F345A044AA52359CD` |
| **`hub_private.zip`** | Private PHP backend (`hub_app`), migrations (`001_initial_schema.sql`), panel adapters, and secure storage layout (`hub_storage`) | `152,311` bytes (`148.74 KB`) | Account home directory (`/home/<user>/`, outside web root) | `ECBEC1E6A9F3CEF99AFBE5435F8971C98C30BC2AA7D15529531A24B35402318C` |
| **`DEPLOYMENT_GUIDE_FA.md`** | Step-by-step Persian deployment, Nginx/cPanel setup, CLI install, and troubleshooting guide | `28,925` bytes | Documentation | `59E643C43D8B8FA36EA4123AB72034A3F51A0BFF6A690A7BD77738219E62A476` |

---

## ⚙️ Server Requirements

- **PHP:** `>= 8.3`
- **Extensions:** `pdo`, `pdo_mysql`, `openssl`, `mbstring`, `json`, `fileinfo`, `ctype`, `gd`
- **Database:** `MySQL >= 8.0` or `MariaDB >= 10.4` (`InnoDB`)
- **Web Server:** Apache, LiteSpeed / OpenLiteSpeed, or Nginx

---

## 🚀 Quick Deployment Steps

For complete instructions, refer to **[DEPLOYMENT_GUIDE_FA.md](./DEPLOYMENT_GUIDE_FA.md)**.

1. **Create a MySQL Database & User** in your hosting control panel (`cPanel`, `DirectAdmin`, or `Plesk`) and grant `ALL PRIVILEGES`.
2. **Upload & Extract Private Backend:** Upload `hub_private.zip` to your home directory (one level above `public_html`, e.g. `/home/<user>/`) and extract it.
3. **Upload & Extract Public Web Files:** Upload `public_html.zip` inside your web root (`public_html/` or `httpdocs/`) and extract it.
4. **Run the Web Installer:** Open `https://your-domain.example/install.php` in your browser.
   - Copy the one-time 32-character token generated in `hub_storage/setup_token.txt`.
   - Verify server diagnostics, test database connection, and create your first admin account.
5. **Lock & Clean Up:** Once installation completes (`installed.lock` created, `setup_token.txt` removed), delete `install.php` from the server using the installer button or File Manager.

---

## 🔒 Security Highlights (Installer v2.1)

- **Out-of-Webroot Isolation:** `hub_app` and `hub_storage` live outside `public_html` (with strict `.htaccess` fallback and Nginx fail-closed detection).
- **Strict Permission Enforcement:** Private directories (`0700`), sensitive files (`0600`), and public directory write-bit (`0022`) verification.
- **Session & CSRF Protection:** `HttpOnly`, `Secure` (on HTTPS), `SameSite=Strict`, `session.use_strict_mode`, setup-token brute-force rate limiting, and session ID regeneration on authentication.
- **Fail-Closed Post-Install Lock:** Re-installation, token regeneration, and unauthenticated self-deletion are permanently blocked once `installed.lock` is written.
- **Shared Hosting `open_basedir` Safe:** `CPanelAdapter` validates `open_basedir` boundaries before inspecting system binaries so JSON installer responses remain clean.

---

## 📖 معرفی سریع (فارسی)

پیام‌رسان **HUB** یک پیام‌رسان تحت وب و PWA مدرن همراه با رمزنگاری سمت سرور (`AES-256-GCM`) و نصب‌کننده هوشمند (`v2.1`) برای هاست‌های اشتراکی (cPanel، DirectAdmin، CyberPanel، Plesk) و سرورهای ابری است.

- **فایل‌های مورد نیاز استقرار:** تنها با دانلود دو فایل `hub_private.zip` و `public_html.zip` و دنبال کردن مراحل [راهنمای جامع استقرار (DEPLOYMENT_GUIDE_FA.md)](./DEPLOYMENT_GUIDE_FA.md) می‌توانید پیام‌رسان را روی دامنه خود راه‌اندازی کنید.
- **حریم خصوصی و امنیت:** هیچ کلید یا تنظیمات حساسی داخل بسته‌ها قرار ندارد و تمامی کلیدهای رمزنگاری و تنظیمات دیتابیس هنگام نصب به‌صورت اختصاصی روی سرور خودتان ساخته می‌شوند.
- **شخصی‌سازی اطلاعات پشتیبانی:** پیش از استقرار، راهنمای بخش ۹ در `DEPLOYMENT_GUIDE_FA.md` را برای جایگزینی اطلاعات تماس نمونه در رابط کاربری مطالعه کنید.

---

## 📄 License

This project is licensed under the **ISC License** — see [LICENSE](./LICENSE) for details.
