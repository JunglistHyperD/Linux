# LPIC-1 102 – Security – Cheat Sheet

Securing local system resources, network access, OpenSSH sessions and file encryption with GPG – the final course of the LPIC-1 series (exam topics 110.1–110.3).

> ➕ = not in the course, added for real-world use. ⚠ = correction to (or update on) what the course says.
>
> ⚠ Only scan (`nmap`) machines you own or are authorised to test. Before changing SSH or login settings on a remote machine, **keep a second session open** so you can't lock yourself out.

Tools that may need installing: `sudo apt install net-tools nmap lsof psmisc` (`apt-cache search <NAME>` finds the package for a program – e.g. `netstat` is in `net-tools`).

---

## 1. Admin rights – sudo

Use **`sudo <COMMAND>`** – root powers for **one command** only. Avoid **`sudo su`** (or `sudo -i`) root shells: an unattended root shell is a gift to anyone who sits down at it or hijacks the session.

```bash
sudo usermod -aG sudo steve      # add steve to the sudo group (wheel on RHEL/Fedora)
sudo gpasswd -d steve sudo       # ➕ remove him again
groups steve                     # check membership
sudo -l                          # ➕ what am I allowed to run?
sudo -l -U steve                 # ➕ what is steve allowed to run?
```

⚠ `-a` matters: `usermod -G sudo steve` **without** `-a` *replaces* all of steve's other supplementary groups.

**`/etc/sudoers`** controls who can do what (reading it needs sudo). **Never edit it directly** – use `visudo`, which checks the syntax before saving (a broken sudoers file can lock everyone out of sudo).

```bash
sudo visudo                              # edit /etc/sudoers safely
sudo visudo -f /etc/sudoers.d/steve      # ➕ better: a drop-in file per rule
sudo visudo -c                           # ➕ check syntax of all sudoers files
```

Sudoers line format – `WHO  WHERE=(AS_WHOM)  WHAT`:

```text
root     ALL=(ALL:ALL) ALL
%sudo    ALL=(ALL:ALL) ALL                       # % = a group – the "user privilege specification" line
steve    ALL=(ALL) /usr/bin/systemctl restart apache2   # ➕ just one command
```

---

## 2. Passwords – passwd, shadow, chage

### /etc/passwd – account details (world-readable)

```text
steve:x:1001:1001:Steve Smith,,,:/home/steve:/bin/bash
  1   2   3    4        5             6          7
```

| # | Field |
|---|---|
| 1 | Username |
| 2 | `x` = the password is in `/etc/shadow` (it used to be stored here – readable by everyone) |
| 3 | UID |
| 4 | Primary GID |
| 5 | ➕ GECOS – full name / comment |
| 6 | Home directory |
| 7 | Login shell (`/usr/sbin/nologin` = no interactive login) |

### /etc/shadow – password hashes (root only)

```text
steve:$y$j9T$...:19700:0:99999:7:::
  1       2        3   4   5   6 7 8 9
```

| # | Field |
|---|---|
| 1 | Username |
| 2 | Password **hash** (➕ `$6$` = SHA-512, `$y$` = yescrypt on modern Ubuntu; `!` or `*` = locked / no password) |
| 3 | Last change (days since 1 Jan 1970) |
| 4 | Min days between changes |
| 5 | Max days before a change is forced |
| 6 | Warning days before expiry |
| 7 | Inactive days after expiry before the account locks |
| 8 | Account expiry date |

```bash
ls -l /etc/passwd /etc/shadow    # -rw-r--r-- root root  vs  -rw-r----- root shadow
sudo getent shadow steve         # ➕ one user's shadow line
```

⚠ The course calls it the "encrypted" password – strictly it's a one-way **hash**. It can't be decrypted, only guessed and compared (brute force), which is why the file is hidden.

### chage – password ageing (📘 exam)

```bash
sudo chage -l steve              # list current settings
sudo chage -M 30 steve           # Max: force a new password every 30 days
sudo chage -m 1 steve            # ➕ min days between changes
sudo chage -W 7 steve            # ➕ warn 7 days before
sudo chage -E 2026-12-31 steve   # ➕ account expires on this date
sudo chage -d 0 steve            # ➕ force a change at next login
```

➕ Lock / unlock: `sudo passwd -l steve` / `-u` · status: `sudo passwd -S steve`.

➕ Password complexity is enforced by **PAM** (`libpam-pwquality`, `/etc/security/pwquality.conf`); **APG** generates random passwords. Aware-of only for the exam.

### /etc/nologin – emergency lockout

```bash
echo "Maintenance until 18:00" | sudo tee /etc/nologin   # block all new non-root logins
sudo rm /etc/nologin                                      # allow logins again
```

- While it exists, **only root** can start new sessions; the file's text is shown to everyone refused.
- ⚠ Being in the **sudo group doesn't help** – if you log out, you can't log back in. On Ubuntu root has no password by default, so you could be stuck (fix: boot from other media / single-user mode and delete the file). **Keep a session open.**
- ⚠ The course's review says "a file named *login*" – it's **`nologin`**.

---

## 3. Auditing SUID / SGID files

**SUID** (`s` in the user `x` position) runs a program **as its owner** – e.g. `/usr/bin/passwd` runs as root so it can write `/etc/shadow`. **SGID** does the same with the group. Useful – and a **huge security hole** if set on the wrong file (a SUID-root shell = instant root for anyone).

```bash
ls -l /usr/bin/passwd           # -rwsr-xr-x  ← the s
sudo chmod u+s <FILE>           # add SUID   (chmod 4755)
sudo chmod u-s <FILE>           # remove SUID
sudo chmod g+s <FILE>           # add SGID   (chmod 2755)
```

⚠ `chmod -s` / `+s` (as in the course) changes **both** SUID and SGID at once – `u±s` / `g±s` is precise.

Find them – audit regularly:

```bash
sudo find / -type f -perm -u=s 2>/dev/null     # SUID   (same as -perm -4000)
sudo find / -type f -perm -g=s 2>/dev/null     # SGID   (same as -perm -2000)
sudo find / -type f -perm /6000 2>/dev/null    # ➕ either
```

⚠ The course says "run the same command using -G for SGID" – it's `-perm -g=s` (or `-2000`), not `-G`.

➕ Baseline and compare (ideal for a cron job):

```bash
sudo find / -xdev -type f -perm /6000 2>/dev/null | sort > ~/suid-baseline.txt
# later…
sudo find / -xdev -type f -perm /6000 2>/dev/null | sort | diff ~/suid-baseline.txt -
```

➕ Mount untrusted filesystems (USB, `/tmp`, shared data) with **`nosuid`** in fstab so SUID bits there are ignored.

---

## 4. Monitoring processes, ports and files

### fuser – which processes are using a file, directory or port

```bash
sudo fuser /                     # PIDs using the root filesystem
sudo fuser -v /                  # verbose: USER, PID, ACCESS, COMMAND
sudo fuser -v /usr/sbin/apache2  # who's running this executable
sudo fuser -v -n tcp 80          # who's using TCP port 80   (or: fuser 80/tcp)
sudo fuser -vm /mnt/data         # ➕ everything on a mounted filesystem (why "target is busy")
sudo fuser -k 80/tcp             # ➕ kill them – careful
```

ACCESS letters: `c` current directory · `e` executable running · `f` open file · `r` root directory · `m` mmap'd file / shared library.

### lsof – list open files

```bash
sudo lsof -u steve               # everything steve has open
sudo lsof -i                     # ➕ all network connections
sudo lsof -i :22                 # ➕ who's using port 22
sudo lsof -p <PID>               # ➕ one process's files
sudo lsof +L1                    # ➕ deleted-but-still-open files
```

### Listening ports – netstat / ss

```bash
sudo netstat -tulpn              # TCP + UDP, listening, with PID/program, numeric (net-tools)
sudo ss -tulpn                   # ➕ the modern replacement – same flags
```

### nmap – what does the network see?

```bash
nmap localhost                   # TCP scan of common ports (default)
sudo nmap -sU localhost          # UDP scan – needs root, slow
sudo nmap -sU -p 53,68,123 localhost   # ➕ just a few UDP ports
nmap -sV localhost               # ➕ identify service versions
nmap -p- localhost               # ➕ all 65535 TCP ports
```

Anything open you don't recognise → investigate (`ss -tulpn` / `fuser` shows which program).

⚠ In the course's example, port **25** is listening because an SMTP **mail server** (MTA) is running and accepting mail – not "outgoing mail".

➕ **Disable services you don't need** – the safest port is a closed one:

```bash
systemctl list-unit-files --state=enabled
sudo systemctl disable --now <SERVICE>
```

### Who's logged in?

| Command | Shows |
|---|---|
| `who` | Who's logged in now |
| `who -b` | Time of the last boot |
| `w` | Who's logged in **and what they're doing** (+ load average) |
| `last` | Login/logout history from **`/var/log/wtmp`** (also reboots) |
| `last steve` · `last reboot` | ➕ One user · boot history |
| `sudo lastb` | ➕ **Failed** logins (`/var/log/btmp`) – brute-force attempts show up here |
| `lastlog` | ➕ Each user's most recent login |

⚠ The course says `last` shows logins "since the beginning of the month" – it shows everything since `wtmp` was started, which is usually **rotated monthly** by logrotate (older data is in `wtmp.1`: `last -f /var/log/wtmp.1`).

➕ SSH login attempts: `journalctl -u ssh` (Ubuntu) · `sudo grep -i 'failed\|accepted' /var/log/auth.log`.

### ➕ ulimit – limit resources per user (exam 110.1)

```bash
ulimit -a                        # show all limits for this shell
ulimit -u 200                    # max user processes (stops fork bombs)
ulimit -n                        # max open files
```

Permanent per-user limits: `/etc/security/limits.conf`.

➕ Automate the checks above in a script run by **cron**, alerting on anything unexpected – nobody runs them by hand often enough.

---

## 5. Network access – super-daemons and TCP wrappers

### inetd / xinetd – the super-daemon

Instead of every network service running all the time, a **super-daemon** listens on their ports and starts the real daemon only when a client connects – and can accept or reject the request first.

| | Config |
|---|---|
| **inetd** (original) | `/etc/inetd.conf` – one line per service |
| **xinetd** (more secure successor) | `/etc/xinetd.conf` (usually just `includedir /etc/xinetd.d`) + one file per service in **`/etc/xinetd.d/`** |
| ➕ **systemd** (today) | **socket units** (`systemctl list-sockets`) do the same job – e.g. Ubuntu's `ssh.socket` |

⚠ Don't confuse **inetd** (network services) with **init** / `inittab` (boot and runlevels).

An xinetd service file – `/etc/xinetd.d/time`:

```text
service time
{
    disable     = yes        # yes = service OFF
    type        = INTERNAL
    id          = time-stream
    socket_type = stream     # stream = TCP, dgram = UDP
    protocol    = tcp
    user        = root
    wait        = no
}
```

inetd.conf line, with the TCP wrapper in front:

```text
telnet  stream  tcp  nowait  root  /usr/sbin/tcpd  in.telnetd
```

### TCP wrappers – /etc/hosts.allow and /etc/hosts.deny

**`tcpd`** (the course says "tcp.d") – or any program built with `libwrap` – checks the client's address against two files before the service is allowed to answer.

```text
# /etc/hosts.allow
sshd : 192.168.1.  127.0.0.1
in.telnetd : LOCAL

# /etc/hosts.deny
ALL : ALL
```

Format: `<DAEMON_LIST> : <CLIENT_LIST>` – keywords `ALL`, `LOCAL`; `192.168.1.` = the whole subnet.

**How it's evaluated** (⚠ the course's version is misleading):

1. `hosts.allow` – first match → **allowed** (`hosts.deny` isn't checked).
2. `hosts.deny` – first match → **denied**.
3. No match in either → **allowed**.

So a "whitelist" only works if `hosts.deny` contains **`ALL : ALL`**. Listing something in `hosts.allow` alone doesn't block anyone else.

➕ Test rules without touching a live service: `tcpdmatch sshd 10.0.0.5` and `tcpdchk` (package `tcpd`).

⚠ TCP wrappers are **legacy**: many modern builds no longer read these files (Fedora/RHEL dropped them; check with `ldd /usr/sbin/sshd | grep libwrap`). Real-world access control uses a **firewall** (➕ `ufw`, `nftables`) – still an exam topic, though.

### AWS equivalents

| Layer | Controls |
|---|---|
| **Network ACL** | Subnet / VPC level – allow **and** deny rules, stateless |
| **Security group** | Instance / resource level – allow rules only, stateful (e.g. open 443 to a source range) |
| **IAM** | Which users/roles can use which AWS services and resources |

---

## 6. OpenSSH – encrypted remote sessions

```bash
ssh steve@<HOST>                 # log in (password, or key if set up)
ssh -p 45123 steve@<HOST>        # non-default port
ssh -v steve@<HOST>              # ➕ verbose – shows why a login fails
scp <FILE> steve@<HOST>:<DIR>/   # secure copy over SSH
scp -r steve@<HOST>:<DIR> .      # ➕ copy a directory back
sftp steve@<HOST>                # ➕ interactive file transfer
```

### The files

| File | Machine | Purpose |
|---|---|---|
| `/etc/ssh/sshd_config` | **Server** (host) | How the SSH **daemon** behaves – port, auth methods, X11… |
| `/etc/ssh/ssh_config` | **Client** | Defaults for outgoing `ssh` connections |
| `~/.ssh/config` | Client | ➕ Per-user client settings / host aliases |
| `/etc/ssh/ssh_host_*_key` + `.pub` | Server | **Host keys** – prove the server's identity, set up encryption |
| `~/.ssh/id_<TYPE>` + `.pub` | Client | **Your** key pair – private stays home, `.pub` gets copied |
| `~/.ssh/authorized_keys` | **Server** | Public keys allowed to log in **as this user** |
| `~/.ssh/known_hosts` | **Client** | Host keys of servers you've connected to – warns you if one changes |

⚠ The course writes "/.ssh" – it's **`~/.ssh`**, in each user's home directory.

### Key types

| Type | Status |
|---|---|
| **Ed25519** | ➕ Recommended – modern, fast, short keys (the default in current OpenSSH) |
| **RSA** | Fine at 3072+ bits (`-b 4096`) – the course's choice |
| ECDSA | OK |
| DSA | ⚠ Deprecated and disabled in current OpenSSH – don't use |
| rsa1 | ⚠ SSH **protocol 1** – removed entirely; all keys today are protocol 2 |

⚠ The course says running `ssh-keygen` with no type creates protocol 1 keys – that's long out of date; the default is now Ed25519 (RSA on older versions).

### sshd_config – hardening the server

```text
Port 45123                      # non-default port – less noise from bots (not real security on its own)
PermitRootLogin no              # ➕ Ubuntu default: prohibit-password
PasswordAuthentication no       # ➕ keys only – once your key works!
PubkeyAuthentication yes
AllowUsers steve alice          # ➕ only these users
X11Forwarding yes               # allow GUI forwarding
```

```bash
sudo sshd -t                    # ➕ test the config before applying
sudo systemctl reload ssh       # apply (service is "ssh" on Ubuntu, "sshd" on RHEL)
```

➕ On Ubuntu put changes in `/etc/ssh/sshd_config.d/<NAME>.conf` rather than editing the main file. On Ubuntu 22.10+ SSH is socket-activated – after changing `Port`: `sudo systemctl daemon-reload && sudo systemctl restart ssh.socket`. On AWS, open the new port in the security group **first**.

### Passwordless (key) login

```bash
ssh-keygen -t ed25519                     # or: ssh-keygen -t rsa -b 4096 – NOT with sudo
ls -l ~/.ssh                              # id_ed25519 (600, private) + id_ed25519.pub (644)
ssh-copy-id steve@<HOST>                  # ➕ the easy way – appends the .pub to authorized_keys
```

The course's manual way:

```bash
scp ~/.ssh/id_rsa.pub steve@<HOST>:~      # copy the public key across
ssh steve@<HOST>                          # last password login
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys    # >> append – never > (would wipe other keys)
chmod 600 ~/.ssh/authorized_keys
exit
ssh steve@<HOST>                          # no password now
```

⚠ **Permissions matter:** sshd silently ignores your key if `~/.ssh` (700), `authorized_keys` (600) or the home directory are writable by others – and falls back to asking for a password. Check `journalctl -u ssh` for "bad ownership or modes".

**Passphrase + agent** – the private key is encrypted with a passphrase; type it **once per session**:

```bash
eval "$(ssh-agent)"              # start the agent (desktops usually have one already)
ssh-add                          # load your key – enter the passphrase once
ssh-add -l                       # ➕ list loaded keys
```

**known_hosts warning** – if a server's host key changes (rebuilt server… or a man-in-the-middle), ssh refuses to connect. If the change is legitimate:

```bash
ssh-keygen -R <HOST>             # ➕ remove the old entry
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub   # ➕ show a key's fingerprint to compare
```

### SSH tunnels

**X11 forwarding** – run a GUI program on the remote machine, displayed on yours:

| Where | Setting |
|---|---|
| **Server** `/etc/ssh/sshd_config` | `X11Forwarding yes` |
| **Client** `/etc/ssh/ssh_config` (or `~/.ssh/config`) | `ForwardX11 yes` – or just use `-X` |

```bash
ssh -X steve@<HOST>              # then run: gedit &   or   xeyes
ssh -Y steve@<HOST>              # ➕ "trusted" X11 – fewer restrictions
```

⚠ It's **uppercase `-X`**. Lowercase `-x` (as in the course's review) **disables** X11 forwarding. The course also says the *client* edits `sshd_config` at one point – the client file is **`ssh_config`**.

➕ **Port forwarding** (also exam 110.3):

```bash
ssh -L 8080:localhost:80 steve@<HOST>    # local: your localhost:8080 → HOST's port 80
ssh -R 9000:localhost:22 steve@<HOST>    # remote: HOST's port 9000 → your port 22
ssh -D 1080 steve@<HOST>                 # dynamic: a SOCKS proxy through HOST
ssh -N -f -L 8080:localhost:80 steve@<HOST>   # no shell, run in the background
```

---

## 7. GPG – encrypting and signing files

**GNU Privacy Guard** encrypts files so they can travel over insecure channels (email, USB, cloud).

**How it works:** GPG makes a random **symmetric** key → encrypts the file with it → encrypts that key with the **recipient's public key** → sends both. The recipient's **private key** unlocks the symmetric key, which unlocks the file. (Public key = padlock you hand out; private key = the only key that opens it.)

Keys live in **`~/.gnupg/`**.

```bash
gpg --gen-key                              # create a key pair (name, email, passphrase)
gpg --full-generate-key                    # ➕ choose type, size and expiry (what the course shows)
gpg --list-keys                            # public keys on your keyring
gpg --list-secret-keys                     # ➕ your private keys
gpg --fingerprint <NAME>                   # ➕ verify a key with its owner
```

- Expiry `0` = never expires – GPG asks you to confirm because it's a bad idea.
- ⚠ The "generate random noise" step (the course's `find | xargs` busywork) is rarely needed now – modern kernels supply entropy without blocking.

**Encrypt and decrypt:**

```bash
gpg -e -r <RECIPIENT> <FILE>               # encrypt for someone → <FILE>.gpg   (➕ the course skips this command)
gpg -e -r <RECIPIENT> -a <FILE>            # ➕ -a = ASCII armour → <FILE>.asc (safe to paste in email)
gpg --output <FILE> --decrypt <FILE>.gpg   # decrypt – asks for your passphrase
gpg -c <FILE>                              # ➕ symmetric only – just a passphrase, no keys needed
```

**Share public keys:**

```bash
gpg --export -a <NAME> > <NAME>.pub        # export your public key (➕ -a = readable text)
gpg --import <NAME>.pub                    # recipient imports it
```

**Revoke a compromised key:**

```bash
gpg --gen-revoke <KEY_ID> > revoke.asc     # make a revocation certificate – do it when you create the key, store it safely
gpg --import revoke.asc                    # revoke the key
```

➕ Modern GPG creates one automatically in `~/.gnupg/openpgp-revocs.d/`. After revoking, re-export / upload the key so others learn it's revoked.

➕ **Signing** (exam 110.3) – proves who wrote a file and that it hasn't changed:

```bash
gpg --clearsign <FILE>                     # readable text + signature → <FILE>.asc
gpg --detach-sign <FILE>                   # signature in a separate <FILE>.sig
gpg --verify <FILE>.sig <FILE>             # check it
```

➕ `gpg-agent` caches your passphrase, like `ssh-agent`. If pinentry fails after `su`/`sudo -u`: `export GPG_TTY=$(tty)`.

---

## 8. AWS key pairs

- **EC2 → Key Pairs → Create key pair** → name it → AWS downloads **`<NAME>.pem`** (the private key – AWS keeps only the public half).
- Restrict it, or ssh refuses to use it:

  ```bash
  chmod 400 ~/<NAME>.pem
  ssh -i ~/<NAME>.pem ubuntu@<PUBLIC_IP>
  ```

- ⚠ The course says "edit the **public** key's permissions" – it's the **private** `.pem` file that must be owner-only.
- Key pairs are **per region** – one made in `us-west-2` can't be selected for an instance in `eu-west-1`. ➕ Work-around: **Import key pair** in the other region using your own public key (`~/.ssh/id_ed25519.pub`).
- On Windows: see the *Lab 2 EC2 Cheat Sheet* (icacls, PEM vs PPK).

---

## Quick revision

| Topic | Commands / facts |
|---|---|
| sudo | `sudo <CMD>` not `sudo su` · `usermod -aG sudo <USER>` (wheel on RHEL) · `/etc/sudoers` via `visudo` · `/etc/sudoers.d/` |
| Accounts | `/etc/passwd` (world-readable, `x` = see shadow) · `/etc/shadow` (root only, hashes + ageing) |
| Ageing | `chage -l` · `-M` max · `-m` min · `-W` warn · `-E` expire · `-d 0` force change |
| Lockout | `/etc/nologin` blocks all non-root logins – keep a session open |
| SUID/SGID | `find / -perm -u=s` (`-4000`) · `-perm -g=s` (`-2000`) · `chmod u±s` / `g±s` · `nosuid` mount |
| Processes | `fuser -v <PATH>` · `fuser -v -n tcp 80` · `lsof -u <USER>` · `lsof -i :22` |
| Ports | `netstat -tulpn` · `ss -tulpn` · `nmap <HOST>` · `nmap -sU` (UDP, root) |
| Logins | `who` · `who -b` · `w` · `last` (wtmp) · `lastb` (btmp, failures) · `lastlog` |
| Limits | `ulimit -a` · `/etc/security/limits.conf` |
| Super-daemon | inetd `/etc/inetd.conf` · xinetd `/etc/xinetd.conf` + `/etc/xinetd.d/` (`disable = yes`) · systemd sockets |
| TCP wrappers | `tcpd` · `/etc/hosts.allow` checked first → `/etc/hosts.deny` → else allowed · whitelist = `ALL : ALL` in deny |
| SSH files | server `sshd_config` · client `ssh_config` · host keys `/etc/ssh/ssh_host_*` · `~/.ssh/authorized_keys` (server) · `~/.ssh/known_hosts` (client) |
| SSH keys | `ssh-keygen -t ed25519` / `-t rsa` · `ssh-copy-id` · `scp` + `cat >> authorized_keys` · 700 / 600 perms |
| Agent | `ssh-agent` · `ssh-add` – passphrase once per session |
| Tunnels | `ssh -X` (X11, needs `X11Forwarding yes` + `ForwardX11 yes`) · `-L` local · `-R` remote · `-D` SOCKS |
| GPG | `--gen-key` · `-e -r` encrypt · `--output f --decrypt f.gpg` · `--export -a` / `--import` · `--list-keys` · `--gen-revoke` |
| AWS | `.pem` = private key · `chmod 400` · `ssh -i` · key pairs per region · SGs (instance) vs NACLs (subnet) vs IAM |

### Exam-style check questions

1. Why prefer `sudo <COMMAND>` over `sudo su`? → Root only for that command; no unattended root shell.
2. Which file defines what sudo group members may do, and how should you edit it? → `/etc/sudoers`, with `visudo`.
3. Add user `steve` to the sudo group without removing his other groups? → `usermod -aG sudo steve`
4. Which group plays the sudo role on Red Hat-family systems? → `wheel`
5. What does the `x` in the second field of `/etc/passwd` mean? → The password hash is in `/etc/shadow`.
6. Why was the password hash moved out of `/etc/passwd`? → `/etc/passwd` must be world-readable; `/etc/shadow` is root-only.
7. Force `steve` to change his password every 30 days? → `chage -M 30 steve`
8. Show a user's password ageing information? → `chage -l <USER>`
9. How do you stop all non-root users logging in during maintenance? → Create `/etc/nologin`.
10. Danger of `/etc/nologin` for a sudo user? → Log out and you can't get back in – only root can.
11. Find all SUID files on the system? → `find / -type f -perm -u=s` (or `-perm -4000`)
12. Find all SGID files? → `find / -type f -perm -g=s` (or `-perm -2000`)
13. Why are SUID files a security risk? → They run with the owner's (often root's) privileges for any user.
14. Which command shows the processes using TCP port 80? → `fuser -v -n tcp 80` (or `lsof -i :80`)
15. What does `fuser -v /` show? → Every process using the root filesystem, with user and command.
16. List all files open by user `steve`? → `lsof -u steve`
17. Which nmap option scans UDP, and what does it need? → `-sU`, root (sudo).
18. Which command shows logged-in users and what they're doing? → `w`
19. Which file does `last` read? → `/var/log/wtmp`
20. Show the time of the last boot? → `who -b` (or `last reboot`)
21. Name the original super-daemon and its config file. → `inetd`, `/etc/inetd.conf`
22. Where are xinetd's per-service files, and how is a service turned off? → `/etc/xinetd.d/`, `disable = yes`
23. What do `/etc/hosts.allow` and `/etc/hosts.deny` control? → TCP wrapper (`tcpd`) access by client address.
24. A host matches both files – allowed or denied? → Allowed – `hosts.allow` is checked first.
25. A host matches neither file? → Allowed.
26. How do you make `hosts.allow` a true whitelist? → Put `ALL : ALL` in `hosts.deny`.
27. Server-side vs client-side SSH config files? → `/etc/ssh/sshd_config` vs `/etc/ssh/ssh_config`
28. Where are the SSH host keys? → `/etc/ssh/ssh_host_*_key` (+ `.pub`)
29. Create an RSA key pair for passwordless login? → `ssh-keygen -t rsa`
30. On which machine does the public key go, and in which file? → The server, `~/.ssh/authorized_keys` of the target user.
31. What is `~/.ssh/known_hosts` for? → Records servers' host keys; warns if one changes.
32. Enter a key's passphrase once per session? → `ssh-agent` + `ssh-add`
33. Two settings needed for X11 forwarding? → `X11Forwarding yes` (server sshd_config), `ForwardX11 yes` (client ssh_config) – or `ssh -X`.
34. `ssh -X` vs `ssh -x`? → `-X` enables X11 forwarding, `-x` disables it.
35. Forward local port 8080 to port 80 on a remote server? → `ssh -L 8080:localhost:80 <USER>@<HOST>`
36. Create a GPG key pair? → `gpg --gen-key`
37. Decrypt `report.gpg` to `report.txt`? → `gpg --output report.txt --decrypt report.gpg`
38. Export your public key to share it? → `gpg --export -a <NAME> > <NAME>.pub`
39. How does a recipient add your public key? → `gpg --import <NAME>.pub`
40. Create and use a revocation certificate? → `gpg --gen-revoke <KEY_ID> > revoke.asc`, later `gpg --import revoke.asc`
41. Which key encrypts the file itself in GPG? → A random symmetric key – itself encrypted with the recipient's public key.
42. Why does `ssh -i key.pem` fail with "UNPROTECTED PRIVATE KEY FILE"? → Permissions too open – `chmod 400 key.pem`.
43. Can you use a key pair created in one AWS region in another? → No – key pairs are regional (but you can import the same public key into another region).
