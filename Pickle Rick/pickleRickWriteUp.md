# Pickle Rick — TryHackMe Writeup

**Platform:** TryHackMe
**Room:** Pickle Rick
**Difficulty:** Easy
**Category:** Linux · Web · Command Injection · Privilege Escalation
**Author:** Juan Carlos Sibrián ([@JuanPalaci](https://github.com/JuanPalaci))

---

## Table of Contents

1. [Overview](#overview)
2. [Reconnaissance](#reconnaissance)
3. [Enumeration](#enumeration)
4. [Initial Foothold — Login Panel & Command Execution](#initial-foothold--login-panel--command-execution)
5. [First Ingredient (Flag 1)](#first-ingredient-flag-1)
6. [Second Ingredient (Flag 2)](#second-ingredient-flag-2)
7. [Privilege Escalation — sudo (ALL) NOPASSWD](#privilege-escalation--sudo-all-nopasswd)
8. [Third Ingredient (Flag 3)](#third-ingredient-flag-3)
9. [Lessons Learned](#lessons-learned)
10. [Remediation](#remediation)

---

## Overview

Pickle Rick is a beginner-friendly Rick and Morty-themed room on TryHackMe. The mission is to help Rick by finding three ingredients (flags) hidden across the web server, leveraging web enumeration, command injection through an authenticated panel, and a classic Linux privilege escalation via `sudo` misconfiguration.

The objective is to capture **three flags** (ingredients) scattered throughout the system:
- **Flag 1** — accessible from the web command panel
- **Flag 2** — requires file system navigation
- **Flag 3** — requires privilege escalation to root

---

## Reconnaissance

### Port Scanning

Initial scan to identify open ports and running services:

```bash
nmap -sC -sV -T4 <target-ip>
```

**Flags used:**
- `-sC` → Run default NSE scripts for service identification
- `-sV` → Service version detection
- `-T4` → Aggressive timing (faster scan)

**Results — open ports identified:**
- **22/tcp — SSH** (OpenSSH)
- **80/tcp — HTTP** (Apache web server)

### Directory Enumeration

Brute-forcing web directories with Gobuster:

```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt
```

This was helpful later, but the most useful information came from manual inspection.

---

## Enumeration

### robots.txt — Hidden Password

The first useful artifact came from `robots.txt`:

```bash
curl http://<target-ip>/robots.txt
```

The file contained a single line — what looked like a random string. This turned out to be a **password** to use later.

```
Wubbalubbadubdub
```

### Source Code Inspection — Username Discovery

Viewing the page source of the home page (`/index.html`) revealed an HTML comment containing a **username**:

```html
<!-- Note to self, remember username: R1ckRul3s -->
```

Combining the username from the source code with the password from `robots.txt`, I had potential credentials to test against any login portal.

### Finding the Login Portal

The default index page had no obvious login link, so I tested common login paths manually:

```
http://<target-ip>/login.php
```

This loaded a login form successfully — confirming the path through directory guessing rather than relying solely on Gobuster output.

---

## Initial Foothold — Login Panel & Command Execution

### Authentication

Logged in using the credentials previously discovered:

```
Username: R1ckRul3s
Password: Wubbalubbadubdub
```

### Command Panel — Filtered Input

After login, a panel appeared with a command input field. I tested basic Linux commands:

```bash
ls
whoami
pwd
```

**Observation:** Most commands worked, but `cat` was filtered/blocked. This is a common defensive measure — but a weak one, since there are many alternative commands to read files.

---

## First Ingredient (Flag 1)

Running `ls` listed the files in the current directory, including a file named something like `Sup3rS3cretPickl3Ingred.txt`. Since `cat` was filtered, I used `less` to read its contents:

```bash
less Sup3rS3cretPickl3Ingred.txt
```

✅ **First ingredient captured.**

> 💡 **Bypass technique:** When a specific binary is filtered, try alternatives: `less`, `more`, `head`, `tail`, `nl`, `sort`, `tac`, or `awk '{print}'` — many tools can read file contents besides `cat`.

---

## Second Ingredient (Flag 2)

I checked the file system layout. By navigating to common user directories:

```bash
ls /home/
ls /home/rick/
```

I noticed the second ingredient was hinted at in a file with a space in the name: `second ingredients`.

To access a file path with spaces in a URL/command context, the path must be quoted:

```bash
less "/home/rick/second ingredients"
```

✅ **Second ingredient captured.**

> 💡 **Pitfall noted:** Initially I tried `less /home/rick/second ingredients` without quotes and it failed (interpreted as two separate arguments). Wrapping the path in quotes resolved it.

---

## Privilege Escalation — sudo (ALL) NOPASSWD

### Checking sudo Permissions

```bash
sudo -l
```

**Output:**
```
User www-data may run the following commands:
    (ALL) NOPASSWD: ALL
```

This is the most extreme misconfiguration possible — the web user can run **any command as root, without a password**. A textbook privilege escalation finding.

### Escalation Steps

From the web command panel, executing commands with `sudo` bypassed normal restrictions:

```bash
sudo bash
sudo su
```

> 💡 **Note:** The web panel didn't always return clear responses for interactive commands like `sudo bash`. I used `whoami` after each attempt to verify whether the privilege change had taken effect.

Once confirmed as root via `whoami`:

```bash
whoami
# Output: root
```

---

## Third Ingredient (Flag 3)

The third ingredient was located in `/root/`:

```bash
ls /root
less /root/3rd.txt
```

✅ **Third ingredient captured.**

---

## Lessons Learned

This room reinforced several important concepts:

1. **`robots.txt` is always worth checking** — it's a common location for exposed information (paths, files, sometimes credentials).
2. **Source code inspection** (HTML comments, JavaScript, embedded variables) frequently reveals secrets developers thought were "hidden."
3. **Blacklist filtering is fragile** — blocking `cat` doesn't prevent file reading when many alternatives exist (`less`, `more`, `tac`, `nl`, etc.). Defense should be allow-list-based or, better, prevent command execution entirely.
4. **File paths with spaces** require quoting. Small syntax detail that breaks many exploit chains for beginners.
5. **`sudo -l` is the first check** on any compromised Linux host. `(ALL) NOPASSWD: ALL` is a critical finding and must be reported.

---

## Remediation

If this were a real-world engagement, my report to the client would include the following recommendations:

| Finding | Severity | Remediation |
|---|---|---|
| Sensitive file paths and a password disclosed in `robots.txt` | High | Never store secrets in `robots.txt`. The file is publicly readable by design. Use proper access controls (auth + authorization) for sensitive resources. |
| Username disclosed in HTML source code comment | Medium | Remove all developer comments from production HTML/JS. Implement a build pipeline that strips comments before deployment. |
| Command execution panel accessible after weak authentication | Critical | Authenticated command execution is inherently dangerous in production. Remove or restrict it to dedicated admin networks with MFA. |
| Weak credentials (simple username and a single dictionary password) | High | Enforce strong password policies; rotate exposed credentials immediately. |
| `cat` filtering is a blacklist-style protection | Medium | Blacklisting individual binaries does not prevent file disclosure. Replace with deny-by-default command execution, or remove the feature entirely. |
| `www-data` granted `(ALL) NOPASSWD: ALL` in sudoers | Critical | Web server users should never have sudo privileges. Remove this entry immediately and audit the sudoers file for all overly permissive entries. |

---

## References

- [TryHackMe — Pickle Rick Room](https://tryhackme.com/room/picklerick)
- [GTFOBins — alternatives to `cat`](https://gtfobins.github.io/)
- [OWASP — Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
- [Linux sudoers best practices](https://www.sudo.ws/docs/man/sudoers.man/)

---

*This writeup is based on personal lab notes taken during the engagement. Screenshots and exact tool outputs were not captured during the original session; commands shown are accurate and reproducible.*