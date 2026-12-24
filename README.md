# DAMN VULNERABLE WEB APP (DVWA) Lab — Step-by-Step Setup

This guide walks through setting up **DVWA (Damn Vulnerable Web Application)** locally on Windows using XAMPP (Apache + MySQL/MariaDB + PHP).

> **Safety note:** DVWA is intentionally vulnerable. Run it only on your own local machine / isolated lab network, never on a public server.

---

## What You Need

1. **XAMPP** (includes Apache, MySQL/MariaDB, PHP) — https://www.apachefriends.org/
2. **DVWA** source files — https://github.com/digininja/DVWA (or https://dvwa.co.uk/)
3. A web browser (Chrome, Firefox, Edge)

---

## Step 1 — Install and Start XAMPP

1. Run the XAMPP installer and install to the default location, e.g. `C:\xampp`.
2. Open the **XAMPP Control Panel**.
3. Click **Start** for both **Apache** and **MySQL**.
4. Confirm both show green/running status and note the ports: Apache `80`, MySQL `3306`.

---

## Step 2 — Place DVWA in the Web Root

1. Download/clone DVWA and extract the folder into XAMPP's `htdocs` directory:

   ```
   C:\xampp\htdocs\dvwa\
   ```

   The folder should directly contain files such as `index.php`, `setup.php`, `login.php`, and a `config` folder.

2. (Optional) If port 80 is already in use, change Apache's port in `C:\xampp\apache\conf\httpd.conf` or use a different port, then browse to `http://localhost:<port>/dvwa`.

---

## Step 3 — Configure the Database Credentials

1. Go to the `config` folder inside DVWA:

   ```
   C:\xampp\htdocs\dvwa\config\
   ```

2. Copy `config.inc.php.dist` and rename the copy to `config.inc.php`.
3. Open `config.inc.php` in a text editor and verify the database settings:

   ```php
   $_DVWA[ 'db_server' ]   = '127.0.0.1';
   $_DVWA[ 'db_database' ] = 'dvwa';
   $_DVWA[ 'db_user' ]     = 'root';
   $_DVWA[ 'db_password' ] = '';      // XAMPP default root password is blank
   $_DVWA[ 'db_port' ]     = '3306';
   ```

   If you set a MySQL root password in XAMPP, enter it in `db_password` instead.

4. Save the file. **If you get a database error later, this is the first file to check.**

---

## Step 4 — Open DVWA in Your Browser

1. Open your browser and go to:

   ```
   http://localhost/dvwa
   ```

   (or `http://127.0.0.1/dvwa`)

2. You will be redirected to the DVWA **Setup / Database setup** page (`setup.php`).

---

## Step 5 — Database setup

Database setup

Click on the 'Create / Reset Database' button below to create or reset your database. If you get an error make sure you have the correct user credentials in /config/config.inc.php

If the database already exists, it will be cleared and the data will be reset.

Backend Database: MySQL

**What this does:** DVWA creates the `dvwa` database, its tables, and the default user accounts (`admin` / `password`, and `user` / `user`). Use this same button any time you want to start the lab over with clean data.

---

## Step 6 — Log In

1. After the database is created, click **Login** (or go to `http://localhost/dvwa/login.php`).
2. Default credentials:

   | Username | Password |
   |----------|----------|
   | `admin`  | `password` |
   | `user`   | `user` |

---

## Step 7 — Set the Security Level

1. In the left menu, click **DVWA Security**.
2. Choose a difficulty level and click **Submit**:

   | Level | Description |
   |-------|-------------|
   | **Low** | Fully vulnerable, no protections — best for learning |
   | **Medium** | Basic filters / partial protection |
   | **High** | Stronger filters, more effort required |
   | **Impossible** | Secure implementation for comparison |

3. Start with **Low**, then raise the level as you practice.

---

## Step 8 — Practice the Labs

From the left menu, work through the vulnerability modules, for example:

- Brute Force
- Command Injection
- CSRF
- File Inclusion (LFI / RFI)
- File Upload
- Insecure CAPTCHA
- SQL Injection (normal & Blind)
- Weak Session IDs
- XSS (Reflected, Stored, DOM)
- CSP Bypass
- JavaScript

To restore the original data at any point, return to the **Setup** page and click **Create / Reset Database** again.

---

## Optional PHP Configuration (for specific modules)

In `C:\xampp\php\php.ini`, restart Apache after any change:

- `allow_url_include = On` — required for the **Remote File Inclusion (RFI)** part of File Inclusion.
- `allow_url_fopen = On` — required for some File Inclusion / reCAPTCHA checks.
- PHP extensions **mysqli** and **gd** must be enabled (enabled by default in XAMPP).

For the Insecure CAPTCHA module, add your reCAPTCHA keys in `config/config.inc.php`:

```php
$_DVWA[ 'recaptcha_public_key' ]  = '';
$_DVWA[ 'recaptcha_private_key' ] = '';
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Could not connect to MySQL" / database error on setup page | Make sure **MySQL is running** in XAMPP Control Panel and that `db_user`, `db_password`, `db_server`, and `db_database` in `/config/config.inc.php` are correct. |
| "Database does not exist" or empty tables | Click **Create / Reset Database** on the setup page. |
| Page shows PHP source code or blank page | Apache/PHP is not configured correctly; restart XAMPP and check `httpd.conf`. |
| Login fails after reset | Use the defaults `admin` / `password`. If changed, click **Create / Reset Database** to restore defaults. |
| Can't reach `http://localhost/dvwa` | Confirm the folder is `C:\xampp\htdocs\dvwa` and Apache is running on port 80 (or use the port you configured). |
| reCAPTCHA / file inclusion warnings | See **Optional PHP Configuration** above; warnings can also be ignored for most modules. |

---

## Quick Checklist

- [ ] XAMPP installed; **Apache** and **MySQL** started
- [ ] DVWA extracted to `C:\xampp\htdocs\dvwa`
- [ ] `config/config.inc.php` created from `.dist` with correct MySQL credentials
- [ ] Visited `http://localhost/dvwa`
- [ ] Clicked **Create / Reset Database**
- [ ] Logged in with `admin` / `password`
- [ ] Security level set (start with **Low**)
