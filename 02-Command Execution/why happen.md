**Why Command Execution (OS Command Injection) happens**

It happens when a program takes user input and **concatenates it directly into a system command** that is then executed by the operating system (via `system()`, `exec()`, `popen()`, `shell_exec()`, etc.).

The program treats the user’s text as part of a shell command instead of pure data. Because shells interpret special characters (`;`, `|`, `&&`, `$()`, backticks, newlines…), an attacker can break out of the intended command and run anything else the web-server user is allowed to run.

### Vulnerable code pattern (the root cause)

Here are realistic examples in common languages:

#### PHP (exactly how many DVWA-style labs are written)

```php
<?php
$ip = $_REQUEST['ip'];          // user-controlled input

// BAD: directly concatenating into a shell command
$output = shell_exec("ping -c 4 " . $ip);

echo "<pre>$output</pre>";
?>
```

If the user submits `127.0.0.1; id`, the command that actually runs is:

```bash
ping -c 4 127.0.0.1; id
```

#### Python

```python
import os
ip = request.form.get("ip")          # user input

# BAD
os.system(f"ping -c 4 {ip}")
```

#### Node.js

```javascript
const { exec } = require("child_process");
const ip = req.body.ip;

// BAD
exec(`ping -c 4 ${ip}`, (err, stdout) => {
  res.send(stdout);
});
```

#### Java

```java
String ip = request.getParameter("ip");

// BAD
Runtime.getRuntime().exec("ping -c 4 " + ip);
```

In all of the above cases the same problem exists: **user data is mixed with code** (the shell command).

---

### Why the special characters work

| Character | Meaning in shell | Effect when injected |
|-----------|------------------|----------------------|
| `;`       | Command separator| Runs a second command |
| `&&`      | AND              | Runs second command only if first succeeds |
| `\|`      | Pipe             | Sends output of first command to second |
| `` ` `` or `$( )` | Command substitution | Executes another command and inserts its output |
| `\n` (newline) | New command     | Starts a new line of shell code |

Example of what the vulnerable PHP becomes:

```
Input:  127.0.0.1; cat /etc/passwd
Actual command:  ping -c 4 127.0.0.1; cat /etc/passwd
```

---

### Safer ways to write the same feature

1. **Never call the shell if you can avoid it**
   Use a language library that does the work without a shell:
   ```python
   import subprocess
   result = subprocess.run(["ping", "-c", "4", ip], 
                           capture_output=True, text=True)
   ```

2. **Strict allow-list / validation**
   ```php
   if (!preg_match('/^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$/', $ip)) {
       die("Invalid IP");
   }
   ```

3. **Escape properly** (last resort)
   ```php
   $safe_ip = escapeshellarg($ip);
   shell_exec("ping -c 4 " . $safe_ip);
   ```

4. **Principle of least privilege**
   Run the web server as a low-privilege user so even if injection occurs the damage is limited.

---

### Summary

| Cause | What the developer did wrong |
|-------|------------------------------|
| Direct concatenation | Put user input straight into a shell command string |
| No validation | Accepted any characters |
| Used a shell | Chose `system()` / `exec()` / `shell_exec()` instead of a safer API |
| High privileges | Web process could run powerful commands |

This is why DVWA’s “Command Execution” page is vulnerable on the Low (and sometimes Medium/High) security levels — the code follows the bad pattern shown above.

Would you like me to show you the exact difference between the Low / Medium / High versions of the DVWA code, or how to safely implement a “ping” feature yourself?
