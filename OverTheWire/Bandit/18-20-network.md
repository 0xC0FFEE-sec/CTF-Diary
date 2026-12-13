# Bandit Levels 18–20: SUID, Remote Execution & Listeners
 
> **Theme:** Bypassing shell restrictions, SUID binaries, client/server role inversion
 
---
 
## Level 17 → 18
**Concept:** Comparing files with `diff`  
**Command(s):**
```bash
diff passwords.old passwords.new
```
**Why:**  
`diff` compares two files line by line and shows only the differences.
 
Output format:
- `<` = line from the **first** file (left in the command)
- `>` = line from the **second** file (right in the command)
- `42c42` = line 42 was **c**hanged
 
The alternative `sort file1 file2 | uniq -u` works but doesn't tell you **which file** each line came from. `diff` is the standard tool for comparing configs, logs, and output before/after an action.
 
**Password:** `OQxXZjELndr90zuhOTDYBEomI0SZITXI`
 
---
 
## Level 18 → 19
**Concept:** Executing commands via SSH without opening an interactive shell  
**Command(s):**
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```
**Why:**  
Someone modified `.bashrc` to log you out immediately when you open an interactive shell. The trap:
```bash
echo 'Byebye !'
exit 0
```
 
`.bashrc` runs only when Bash starts an **interactive** shell. When you pass a command directly to SSH (`ssh user@host command`), it runs a **non-interactive** shell — `.bashrc` never executes, so the trap doesn't trigger.
 
**Key concept:** `.bashrc` is a configuration file that runs automatically when you open an interactive Bash session. It sets up aliases, variables, and the prompt. Other config files include `.bash_profile` (login shells) and `/etc/profile` (system-wide). Most systems have `.bash_profile` load `.bashrc`, so `.bashrc` usually runs in both cases.
 
**Pentesting insight:** Sometimes you can't get a full interactive shell, but you can still execute single commands. This is a valid attack vector.
 
**Password:** `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`
 
---
 
## Level 19 → 20
**Concept:** SUID binaries — executing commands with another user's privileges  
**Command(s):**
```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```
**Why:**  
`bandit20-do` is a **SUID binary** — when executed, it runs with the permissions of its **owner** (bandit20), not yours (bandit19).
 
SUID (Set User ID) is visible in file permissions as an `s` instead of `x`:
```
-rwsr-x---  →  the 's' means SUID is active
```
 
This is one of the first things a pentester checks after gaining access:
```bash
find / -perm -4000 -type f 2>/dev/null
```
This finds all SUID files on the system. A SUID binary owned by root lets you run commands **as root**.
 
**Permissions in octal:**
- `4000` = SUID bit
- `2000` = SGID bit (same concept, but for the group)
- `1000` = Sticky bit
 
The `-` before `4000` in `find -perm -4000` means "at least this bit set" (not "exactly these permissions").
 
**Password:** `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`
 
---
 
## Level 20 → 21
**Concept:** Setting up a listener and understanding client/server role inversion  
**Command(s):**
```bash
# Terminal 1: start a listener
nc -lp 8080
 
# Terminal 2: run the SUID binary
./suconnect 8080
 
# Back in Terminal 1: paste the current level's password
# The binary verifies it and sends back the next password
```
**Why:**  
The SUID binary connects to a port **you specify** and reads a line. If that line matches the current password, it sends back the next one.
 
You had to create a **listener** with `nc -lp <port>` — essentially a temporary server — and then have the binary connect to it.
 
**Role inversion insight:**  
Normally: server has the logic, client asks.  
Here: **you** (with `nc`) were the "server" but just passed data. The **binary** was the "client" but had all the verification logic.
 
This is exactly what happens with **reverse shells** in pentesting:
- The victim machine **connects to you** (it's the client)
- You're listening (you're the server)
- But who executes commands is the victim
 
Why? Firewalls often block **inbound** connections but allow **outbound** ones. So you make the connection start from inside.
 
**Key pattern:**  
> "Client and server are just **connection roles** — they don't define who has the logic or the control."
 
**Password:** `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY`
 
