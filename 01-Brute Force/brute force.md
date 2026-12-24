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