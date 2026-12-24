**Command Execution in DVWA** (the page at `/vulnerabilities/exec/`) is a classic **OS command injection** vulnerability lab.

### How it works (high level)

1. The page shows a simple form that asks for an IP address (or hostname) to “ping”.
2. The backend takes whatever you type and builds a shell command like:
   ```bash
   ping -c 4 <what-you-typed>
   ```
   (or the Windows equivalent on a Windows DVWA install).
3. It then runs that command on the server’s operating system and shows you the output.

Because the application does **not** properly sanitize or restrict the input, an attacker can inject extra shell commands by using metacharacters such as:

- `;` (command separator)
- `|` (pipe)
- `&&` / `||`
- backticks `` ` `` or `$( )`
- newlines, etc.

### Simple example of the vulnerability

If you enter a normal IP:
```
127.0.0.1
```
the server runs something like:
```bash
ping -c 4 127.0.0.1
```

If you enter:
```
127.0.0.1; id
```
(or `127.0.0.1 && whoami`, etc.), the server ends up running:
```bash
ping -c 4 127.0.0.1; id
```
and you get the output of both the ping **and** the `id` command.

### Why it happens

- User input is concatenated directly into a system command string.
- No (or insufficient) input validation / escaping / allow-listing.
- The web-server process has permission to execute shell commands.

### Security levels in DVWA

DVWA has four difficulty levels that change how the input is handled:

| Level    | Typical protection                          | Result                          |
|----------|---------------------------------------------|---------------------------------|
| Low      | Almost none                                 | Easy injection                  |
| Medium   | Some blacklisting of characters             | Still bypassable                |
| High     | Better filtering / limited characters       | Harder but often still possible |
| Impossible | Proper sanitization + safe API             | Not vulnerable                  |

### Important notes

- This is **intentionally vulnerable** training software. Use it only on systems you own or have explicit permission to test (your own lab VM, CTF, etc.).
- The same class of bug (command injection) appears in real applications when developers build system commands from user input without proper safeguards.
- Modern safe practice is to avoid shelling out entirely when possible, or to use carefully parameterized APIs / allow-lists, never raw string concatenation.

If you tell me which DVWA security level you’re currently on (Low / Medium / High) and what you’re trying to understand or achieve, I can walk through the exact behavior and common techniques for that level.
