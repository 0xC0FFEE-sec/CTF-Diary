# Bandit Levels 14–17: SSH Keys & Network Services
 
> **Theme:** SSH key authentication, secure copy, netcat, OpenSSL, port scanning
 
---
 
## Level 13 → 14

**Concept:** SSH key-based authentication — logging in with a private key instead of a password  

**Command(s):**

```bash
# Download the key to your machine (run from YOUR terminal, not the server)
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
 
# Set correct permissions (SSH refuses keys that are too open)
chmod 600 sshkey.private
 
# Connect using the key
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
 
# Read the password
cat /etc/bandit_pass/bandit14

```

**Why:**  SSH supports authentication via private key instead of password. The `-i` flag specifies the identity file (private key).
 
`chmod 600` is mandatory — SSH checks file permissions and **refuses** to use a key that other users can read. This is a security-by-default design: if your private key is readable by others, it's compromised.
 
`scp` (Secure Copy) must be run from the **orchestrating machine** (your Kali), not from the remote server — the server doesn't know how to reach "kali".
 
**Password:** `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`
 
---
 
## Level 14 → 15

**Concept:** Sending data to a network service with netcat  

**Command(s):**

```bash
nc localhost 30000
# Then paste the current level's password
```

**Why:**  

`nc` (netcat) opens a raw TCP connection to a host and port. Here, a service on `localhost:30000` expects the current password and returns the next one. Netcat is the "Swiss army knife" of networking — it can connect to services, send/receive data, and even listen for incoming connections.
 
**Password:** `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`
 
---
 
## Level 15 → 16

**Concept:** Encrypted communication with OpenSSL  

**Command(s):**

```bash
openssl s_client -connect localhost:30001 -quiet
# Then paste the current level's password
```

**Why:**  The service on port 30001 requires **SSL/TLS encryption**. Plain `nc` won't work here because the connection must be encrypted.

`openssl s_client` establishes an SSL/TLS connection — think of it as "encrypted netcat".
 
The `-quiet` flag suppresses certificate details and handles KEYUPDATE events that would otherwise break the connection. An alternative is `-ign_eof`, which prevents the connection from closing when it receives an EOF signal.
 
**SSH vs OpenSSL:**  
- SSH = secure **shell** (remote login, command execution)  
- OpenSSL = secure **communication** (encrypted data transfer, certificates)
 
**Tip:** The `-connect` option doesn't appear in `man openssl` but shows up in `openssl s_client -help`. Man pages and `--help` can differ — check both.
 
**Password:** `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`
 
---
 
## Level 16 → 17

**Concept:** Port scanning + SSL service identification  

**Command(s):**

```bash
# Scan the port range to find open ports
nmap -p31000-32000 localhost
 
# Connect to each candidate with SSL and submit the password
openssl s_client -connect localhost:<port> -quiet
 
# The correct port returns an RSA private key instead of echoing back
# Save the key, set permissions, and connect
chmod 600 bandit17.key
ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
```

**Why:**  This level combines multiple skills:
1. **Port scanning** (`nmap`) to discover which ports are open in a range
2. **Service identification** — some ports just echo back (not useful), one returns a private key
3. **SSH key authentication** — same pattern as level 13→14
 
This is a mini penetration test workflow: scan → identify → exploit → access.
 
**Password:** *(access via SSH key)*
 
