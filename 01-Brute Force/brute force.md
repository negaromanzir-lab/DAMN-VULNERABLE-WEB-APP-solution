## hydra 192.168.56.102 http-form-post "/dvwa/login.php:username=^USER^&password=^PASS^&Login=submit:Login failed" -L users.txt -P pass.txt 
Hydra v9.6 (c) 2023 by van Hauser/THC & David Maciejak - Please do not use in military or secret service organizations, or for illegal purposes (this is non-binding, these *** ignore laws and ethics anyway).

Hydra (https://github.com/vanhauser-thc/thc-hydra) starting at 2026-12-24 08:15:38
[DATA] max 16 tasks per 1 server, overall 16 tasks, 156 login tries (l:12/p:13), ~10 tries per task
[DATA] attacking http-post-form://192.168.56.102:80/dvwa/login.php:username=^USER^&password=^PASS^&Login=submit:Login failed
[80][http-post-form] host: 192.168.56.102   login: admin   password: admin
1 of 1 target successfully completed, 1 valid password found
Hydra (https://github.com/vanhauser-thc/thc-hydra) finished at 2026-12-24 08:15:45

Guessing the password for user 'admin' was successful. The valid credentials are:
Username: admin
Password: admin

---

## Step-by-Step Walkthrough (One Step at a Time)

This walks through the exact command above and how it found `admin` / `admin` on the DVWA login form.

### Step 1 — Confirm the Target and Lab Scope
- **Target IP:** `192.168.56.102` — the host running the DVWA web server (typically a VirtualBox Host-Only lab VM).
- **Service:** HTTP on port `80`, with the login page at `/dvwa/login.php`.
- **Rule:** Only run this against your own lab VM or a system you are explicitly authorized to test.

### Step 2 — Prepare the DVWA Lab
1. Make sure the web server (Apache/XAMPP) and MySQL are running on `192.168.56.102`.
2. Open `http://192.168.56.102/dvwa` in your browser and confirm the login page loads.
3. For learning, set **DVWA Security → Low** (log in first with the default `admin` / `password`) so no extra protections interfere with the exercise.

### Step 3 — Create the Wordlists
In the same folder where you will run Hydra, create two text files with one entry per line:

- `users.txt` — candidate usernames (12 entries in this run, e.g. `admin`, `user`, `root`, `test`, ...)
- `pass.txt` — candidate passwords (13 entries in this run, e.g. `admin`, `password`, `123456`, ...)

Include the real credentials in your lists to demonstrate a successful guess. Your run tested **12 users × 13 passwords = 156 combinations** (`l:12/p:13`).

### Step 4 — Inspect the Login Form Before Attacking
1. Open `http://192.168.56.102/dvwa/login.php` and view the page source (or use DevTools → Network, then submit a deliberately wrong login).
2. Note the exact details needed for Hydra:
   - **POST path:** `/dvwa/login.php`
   - **Form field names:** `username`, `password`, and the submit button's `name`/`value` (e.g. `Login=submit` or `Login=Login`)
   - **Failure response text:** `Login failed` — the string that appears when credentials are wrong
3. Submit one wrong password and confirm `Login failed` really appears in the response body; otherwise Hydra cannot tell failed from successful attempts.

### Step 5 — Understand the Command Token by Token

```bash
hydra 192.168.56.102 http-form-post "/dvwa/login.php:username=^USER^&password=^PASS^&Login=submit:Login failed" -L users.txt -P pass.txt
```

| Part | Meaning | How It Works |
| --- | --- | --- |
| `hydra` | Tool executable | Launches THC-Hydra, a fast network authentication cracker. |
| `192.168.56.102` | Target IP | The host running the web server (typically a VirtualBox Host-Only lab VM). |
| `http-form-post` | Protocol / module | Tells Hydra to authenticate by sending HTTP `POST` form requests rather than Basic Auth or SSH. |
| `"/dvwa/login.php:..."` | Form-post specification | A colon-delimited string with **3 subfields** (see below). |
| `-L users.txt` | Username list | Path to a file containing candidate usernames, one per line. |
| `-P pass.txt` | Password list | Path to a file containing candidate passwords, one per line. |

**Inside the `http-form-post` argument** — split by unescaped colons (`:`) into three parts:

1. **Request path:** `/dvwa/login.php` — the endpoint receiving the `POST` submission.
2. **POST body template:** `username=^USER^&password=^PASS^&Login=submit` — URL-encoded form parameters. Hydra substitutes `^USER^` and `^PASS^` on every attempt. `Login=submit` mimics clicking the submit button.
3. **Failure signature:** `Login failed` — a substring Hydra looks for in the HTTP response to classify an attempt as **unsuccessful**. Responses without that marker are flagged as potential valid logins.

### Step 6 — Run the Command
1. Open a terminal in the folder containing `users.txt` and `pass.txt`.
2. Paste the command from Step 5 and press Enter.
3. Hydra starts its worker tasks and tries username/password pairs from the two lists:

```text
[DATA] max 16 tasks per 1 server, overall 16 tasks, 156 login tries (l:12/p:13), ~10 tries per task
[DATA] attacking http-post-form://192.168.56.102:80/dvwa/login.php:username=^USER^&password=^PASS^&Login=submit:Login failed
```

### Step 7 — Read the Result
```text
[80][http-post-form] host: 192.168.56.102   login: admin   password: admin
1 of 1 target successfully completed, 1 valid password found
```
- The `[80][http-post-form]` tag confirms the port and module used.
- `login: admin   password: admin` is the valid pair Hydra found (its response did **not** contain `Login failed`).
- `1 of 1 target ... 1 valid password found` means the run finished cleanly with one hit, in about 7 seconds (`08:15:38` → `08:15:45`).

### Step 8 — Verify the Credentials Manually
1. Go to `http://192.168.56.102/dvwa/login.php` in your browser.
2. Enter `admin` / `admin` (or the credential pair Hydra reported) and click **Login**.
3. Confirm you reach the DVWA main page — this proves the hit was a real login and not a false positive.

### Step 9 — Watch Out for These Practical Lab Caveats
- **CSRF / Anti-CSRF tokens:** On Medium/High/Impossible security levels, `login.php` often includes a hidden `user_token` field. A static `http-form-post` string without token handling will fail or give false negatives; use a token-aware approach or stick to the level where the form has no dynamic token.
- **Submit button value mismatch:** DVWA's HTML form frequently uses `Login=Login` rather than `Login=submit`. Check the actual `name` and `value` attributes in the page source or a captured request. A wrong submit value can make *every* response lack `Login failed`, causing mass false positives.
- **False positives / negatives:** Always verify the exact failure string in a real failed response, and watch for HTTP `302` redirects on success (Hydra's `http-form-post` checks the response body by default; `H=...` or the `http-post-form` failure/success options can be added when needed).

### Step 10 — Clean Up / Repeat
- To restore DVWA's default data after testing, open `http://192.168.56.102/dvwa/setup.php` and click **Create / Reset Database**.
- Change the security level and repeat Step 4 → Step 6 to observe how protections affect the attack.

---

## Defense Mechanisms — How to Stop This Hydra Attack (Step by Step)

To stop a Hydra `http-form-post` brute-force or dictionary attack like the one against `/dvwa/login.php`, web applications rely on layered **defense in depth**—combining controls that slow down, break, detect, and neutralize automated credential guessing. Apply the steps below one layer at a time.

### Layer 1 — Primary Authentication Defenses (Strongest)

#### Step 11 — Enable Multi-Factor Authentication (MFA / 2FA)
- Widely considered the single strongest defense against password guessing and credential stuffing.
- Even if Hydra finds a valid username and password, login still fails without the second factor (e.g., TOTP app, hardware security key/passkey).
- **Effect on this attack:** The hit `login: admin   password: admin` would not grant access.

#### Step 12 — Add Rate Limiting & Exponential Backoff
- Track failed attempts **server-side**, both:
  - **Per account** — stops attackers rotating IP addresses against one user.
  - **Per source IP** — catches password spraying across many users.
- Instead of instantly locking out a user (which attackers can abuse as a Denial-of-Service switch), introduce an increasing delay between failures (e.g., `2s → 4s → 8s`).
- **Effect on this attack:** 156 requests in ~7 seconds becomes impractical.

#### Step 13 — Temporary Account Lockout
- Lock the account temporarily after a set threshold of consecutive failed attempts (e.g., 5–10 failures).
- This is what DVWA's **Impossible** security level uses alongside random delays.
- **Effect on this attack:** Hydra's wordlist exhausts attempts without ever reaching the real password (or triggers delays/lockout early).

### Layer 2 — Breaking Automated Tools (Like Hydra)

#### Step 14 — Anti-CSRF Tokens (`user_token`)
- Generate a unique, unpredictable hidden token per request and validate it server-side upon form submission.
- A static Hydra `http-form-post` string cannot guess changing tokens, forcing attackers to write custom scraping scripts instead.
- (Note: CSRF tokens alone slow down simple tools, so they must be paired with rate limiting.)

#### Step 15 — CAPTCHA / Challenge-Response
- Trigger a human-verification challenge (e.g., reCAPTCHA, hCaptcha, Cloudflare Turnstile) after a few failed login attempts.
- Since Hydra does not execute browser JavaScript, it cannot solve dynamic challenges.

#### Step 16 — Uniform Error Messages & Timing
- Return the exact same HTTP status code, body text, and response timing whether the username doesn't exist, the password is wrong, or the account is locked.
- This stops **username enumeration** before a password attack even begins—so `-L users.txt` cannot reliably identify valid accounts.

### Layer 3 — Password & Storage Hardening

#### Step 17 — Strong Password Policies & Breach Screening
- Enforce long, unique passwords and reject common or previously leaked passwords (like those inside standard `pass.txt` wordlists) at registration and password change.
- **Effect on this attack:** Weak guesses such as `admin` are never accepted as valid passwords.

#### Step 18 — Modern Password Hashing
- Always hash passwords with a slow, memory-hard algorithm like **Argon2id** or **bcrypt** (`password_hash()` in PHP) rather than unsalted MD5/SHA-1, so leaked databases cannot be cracked offline.

#### Step 19 — Parameterized Queries
- Use prepared statements for the login SQL query.
- Otherwise, an attacker can skip brute-forcing entirely and bypass login with SQL injection (e.g., `admin' --`).
- **Effect on this attack:** Guessing passwords becomes unnecessary if the login query is injectable.

### Layer 4 — Detection, Monitoring & Infrastructure

#### Step 20 — IP Blocking & WAF / Fail2ban
- Tools like **Fail2ban** or a Web Application Firewall (WAF) automatically ban source IPs generating spikes of failed HTTP `POST` login requests.
- Effective against single-host tools like Hydra, though less effective against distributed botnets.

#### Step 21 — Authentication Logging & Alerting
- Log every login attempt (timestamp, username, source IP, user agent, outcome).
- Alert on both **high failures per account** (targeted brute force) and **one IP hitting many accounts** (password spraying).

---

### Quick Mapping — Defense vs. This Hydra Command

| Part of the Attack | Best Countermeasures |
| --- | --- |
| `-L users.txt` (username guessing) | Step 16 uniform errors/timing, Step 12 per-IP rate limiting |
| `-P pass.txt` (common password list) | Step 17 breach screening & strong passwords, Step 13 lockout |
| `http-form-post` static request | Step 14 `user_token`, Step 15 CAPTCHA |
| Fast repeated `POST /dvwa/login.php` | Step 12 backoff, Step 20 Fail2ban/WAF |
| Valid pair `admin` / `admin` | Step 11 MFA, Step 18 password hashing |
| Bypassing login without guessing | Step 19 parameterized queries |
| Silent repeated attempts | Step 21 logging & alerting |

> **Lab comparison:** Set DVWA Security to **Impossible** and repeat Step 4 → Step 6 to see layered protections (lockout/delays, CSRF tokens, uniform responses, prepared statements) break this exact Hydra command.