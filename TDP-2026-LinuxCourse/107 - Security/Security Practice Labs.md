# Ubuntu Security Practice Labs

Hands-on exercises for the **LPIC-1 102 Security** course on a plain Ubuntu machine (VM or EC2). They follow the *Security Cheat Sheet* in this folder.

> **How to use this**
>
> - Try each task **before** opening the *Solution* box.
> - Each lab ends with **Check yourself** questions – answer them without looking.
> - 📘 = exam topic · ⚠ = take care · `<CAPS>` = replace with your own value.
> - You only need **one machine**: SSH, keys and tunnels are practised by connecting to `localhost` as a second user (`alice`).
> - ⚠ **Take a VM snapshot first.** These labs change sudo, SSH and login settings – the easiest fix for a lockout is a rollback.
> - ⚠ Keep a spare root shell open while changing sudo, SSH or login settings: open a second terminal and run `sudo -i`.
> - ⚠ Only `nmap` your own machine.

## Progress

- [ ] 0 – Setup
- [ ] 1 – sudo and sudoers
- [ ] 2 – Accounts, shadow and password ageing
- [ ] 3 – Emergency lockout with /etc/nologin
- [ ] 4 – SUID / SGID audit
- [ ] 5 – Processes, open files and ports
- [ ] 6 – Who's logged in?
- [ ] 7 – Resource limits
- [ ] 8 – Super-daemons and TCP wrappers
- [ ] 9 – OpenSSH server configuration
- [ ] 10 – Key-based login
- [ ] 11 – SSH tunnels
- [ ] 12 – GPG encryption
- [ ] 13 – GPG signing and revocation
- [ ] 14 – AWS key pairs (optional)
- [ ] 15 – Capstone challenges
- [ ] Cleanup

---

## Lab 0 – Setup

Install the tools and a test web server, and create two test users:

```bash
sudo apt update
sudo apt install -y openssh-server net-tools nmap lsof psmisc tcpd xinetd apache2 x11-apps gnupg
sudo useradd -m -s /bin/bash alice 2>/dev/null; sudo passwd alice
sudo useradd -m -s /bin/bash bob 2>/dev/null; sudo passwd bob
mkdir -p ~/seclabs && cd ~/seclabs
```

Check that SSH works with a password:

```bash
ssh alice@localhost      # accept the host key (yes), enter alice's password, then: exit
```

---

## Lab 1 – sudo and sudoers

**Goal:** control who gets admin rights, and how much.

1. 📘 Which groups are you in? Which group gives sudo rights on Ubuntu? Show its line in `/etc/group`.
2. 📘 Try `cat /etc/sudoers` without sudo – what happens? View it with sudo and find the `%sudo` line.
3. As `alice`, try `sudo whoami`. What happens and where is it logged?
4. 📘 Add `alice` to the `sudo` group **without** removing her other groups. Log in as her again and retry `sudo whoami`.
5. ➕ Show what alice is allowed to run with `sudo -l -U alice`. Remove her from the group again.
6. 📘 Using `visudo -f`, create `/etc/sudoers.d/bob` so that `bob` can run **only** `systemctl restart apache2` as root.
7. Test it as bob: restart apache2 (works), then `sudo cat /etc/shadow` (refused).
8. ⚠ Deliberately type a syntax error in `visudo` (e.g. `bob ALL=`) and save – what does visudo do? Choose the option that keeps the file working.
9. Explain why `sudo su` is discouraged, then compare `sudo whoami` with `sudo -i` followed by `whoami` and `exit`.

<details><summary>Solution</summary>
<pre><code>groups; id; grep '^sudo:' /etc/group
cat /etc/sudoers                       # Permission denied
sudo grep -v '^#' /etc/sudoers | grep -v '^$'
ssh -t alice@localhost 'sudo whoami'   # "alice is not in the sudoers file"
sudo journalctl -t sudo -n 5           # or: sudo grep sudo /var/log/auth.log | tail
sudo usermod -aG sudo alice; groups alice
ssh -t alice@localhost 'sudo whoami'   # root – group membership applies at login
sudo -l -U alice
sudo gpasswd -d alice sudo
sudo visudo -f /etc/sudoers.d/bob
# add the line:  bob ALL=(root) /usr/bin/systemctl restart apache2
sudo visudo -c
ssh -t bob@localhost 'sudo systemctl restart apache2 &amp;&amp; echo OK'
ssh -t bob@localhost 'sudo cat /etc/shadow'   # "not allowed to execute"</code></pre>
<p>visudo checks the syntax and asks “What now?” – press <code>e</code> to re-edit, or <code>x</code> to exit without saving. Never <code>Q</code> (save anyway).</p>
</details>

**Check yourself:** Why use `visudo` rather than an editor? What does the `%` mean in `%sudo ALL=(ALL:ALL) ALL`? What does `usermod -G` without `-a` do?

---

## Lab 2 – Accounts, shadow and password ageing

**Goal:** read account files and enforce password policy.

1. 📘 Compare the permissions and owners of `/etc/passwd` and `/etc/shadow`.
2. 📘 Show alice's line in each file. Name every field. Which hashing algorithm does her hash prefix show (`$6$`, `$y$`…)?
3. Which accounts have a `nologin` or `false` shell? Why do system accounts have them?
4. 📘 Show alice's password ageing with `chage -l`.
5. 📘 Force alice to change her password every 30 days, warn her 7 days before, and allow at most one change per day.
6. Make alice change her password at her next login. Log in as her to see it happen.
7. Set bob's account to expire at the end of the year. Check it with `chage -l`.
8. ➕ Lock bob's password, check its status with `passwd -S`, look at the `!` in shadow, and try an SSH login. Unlock it.

<details><summary>Solution</summary>
<pre><code>ls -l /etc/passwd /etc/shadow
grep '^alice:' /etc/passwd; sudo grep '^alice:' /etc/shadow
grep -E 'nologin|false' /etc/passwd | cut -d: -f1,7
sudo chage -l alice
sudo chage -M 30 -W 7 -m 1 alice
sudo chage -d 0 alice; ssh alice@localhost     # "You are required to change your password immediately"
sudo chage -E $(date +%Y)-12-31 bob; sudo chage -l bob
sudo passwd -l bob; sudo passwd -S bob; sudo grep '^bob:' /etc/shadow
ssh bob@localhost                              # password refused
sudo passwd -u bob</code></pre>
<p>System accounts (www-data, daemon…) run services – nobody should be able to log in as them interactively.</p>
</details>

**Check yourself:** What does each of the 9 shadow fields mean? Is a shadow hash encrypted or hashed – and why does it matter?

---

## Lab 3 – Emergency lockout with /etc/nologin

**Goal:** block non-root logins safely.

⚠ Before you start, open a second terminal and run `sudo -i`. Don't close that terminal or log out until this lab is finished.

1. 📘 Create `/etc/nologin` containing a maintenance message.
2. Try `ssh alice@localhost`. What do you see?
3. Try `ssh $USER@localhost` (your own sudo user). Does sudo membership let you in?
4. Remove the file and try again.
5. Think it through: if you'd logged out of every session with the file in place, how would you recover on Ubuntu (where root has no password)?

<details><summary>Solution</summary>
<pre><code>echo "System maintenance until 18:00 – try later" | sudo tee /etc/nologin
ssh alice@localhost        # message shown, connection closed
ssh $USER@localhost        # also refused – only root gets in
sudo rm /etc/nologin
ssh alice@localhost        # works again</code></pre>
<p>Recovery: reboot into recovery / single-user mode from the GRUB menu (or boot from a live USB, or on AWS attach the volume to another instance), then delete <code>/etc/nologin</code>.</p>
</details>

**Check yourself:** Who can still log in while `/etc/nologin` exists? What's the difference between `/etc/nologin` and a user's shell being `/usr/sbin/nologin`?

---

## Lab 4 – SUID / SGID audit

**Goal:** find privilege-escalation risks.

1. 📘 Look at `/usr/bin/passwd`. Where's the SUID bit? Why does `passwd` need it?
2. 📘 List every SUID file on the system, then every SGID file. Count them.
3. Save a baseline of all SUID/SGID files on the root filesystem to `~/seclabs/suid-baseline.txt`.
4. **Plant a backdoor:** copy `/usr/bin/id` to `/usr/local/bin/myid`, make it owned by root and SUID. Run `myid` as alice – look at `euid`.
5. Re-run the scan and `diff` it against the baseline – does your planted file show up?
6. 📘 Remove the SUID bit from `myid` (use the precise `u-s` form), confirm with `ls -l`, then delete it.
7. ➕ Write `~/seclabs/suid-check.sh`, which prints "OK" if nothing has changed since the baseline and lists the differences if something has.

<details><summary>Solution</summary>
<pre><code>ls -l /usr/bin/passwd      # -rwsr-xr-x – passwd writes root-owned /etc/shadow
sudo find / -type f -perm -u=s 2&gt;/dev/null
sudo find / -type f -perm -g=s 2&gt;/dev/null
sudo find / -type f -perm -4000 2&gt;/dev/null | wc -l
sudo find / -xdev -type f -perm /6000 2&gt;/dev/null | sort &gt; ~/seclabs/suid-baseline.txt
sudo cp /usr/bin/id /usr/local/bin/myid; sudo chown root:root /usr/local/bin/myid; sudo chmod u+s /usr/local/bin/myid
ssh alice@localhost /usr/local/bin/myid       # euid=0(root)
sudo find / -xdev -type f -perm /6000 2&gt;/dev/null | sort | diff ~/seclabs/suid-baseline.txt -
sudo chmod u-s /usr/local/bin/myid; ls -l /usr/local/bin/myid; sudo rm /usr/local/bin/myid
cat &gt; ~/seclabs/suid-check.sh &lt;&lt; 'EOF'
#!/bin/bash
BASE=~/seclabs/suid-baseline.txt
NOW=$(sudo find / -xdev -type f -perm /6000 2&gt;/dev/null | sort)
if diff -q "$BASE" &lt;(echo "$NOW") &gt; /dev/null; then echo "OK"; else diff "$BASE" &lt;(echo "$NOW"); fi
EOF
chmod +x ~/seclabs/suid-check.sh; ~/seclabs/suid-check.sh</code></pre>
</details>

**Check yourself:** What are the octal values of SUID and SGID? Why is a SUID-root copy of `bash` so dangerous? What does the `nosuid` mount option do?

---

## Lab 5 – Processes, open files and ports

**Goal:** see what's running, what it has open and what's listening.

1. 📘 Show the processes using the root filesystem with `fuser`, first briefly and then verbosely. What do the ACCESS letters mean?
2. 📘 Who's running the `apache2` executable?
3. 📘 Which processes are using TCP port 80? And port 22?
4. In a second terminal, `cd /tmp` and leave it there. Find that shell with `fuser -v /tmp`.
5. 📘 SSH in as alice in another terminal. List everything alice has open with `lsof -u alice`.
6. List all network connections with `lsof -i`, then only port 22.
7. 📘 Show listening TCP/UDP ports with program names using `netstat`, then `ss`.
8. 📘 Scan localhost with `nmap`. Match each open port to its program.
9. 📘 Scan a few UDP ports with `nmap -sU` – try without sudo first.
10. Start a rogue listener: `nc -l 4444 &`. Find it with `ss`, `nmap -p 4444` and `fuser`. Kill it with `fuser -k`.
11. ➕ Stop and disable a service you don't need (e.g. apache2 after these labs), then show that its port has closed.

<details><summary>Solution</summary>
<pre><code>sudo fuser /; sudo fuser -v /
# c cwd · e executable · f open file · r root dir · m mmap / shared lib
sudo fuser -v /usr/sbin/apache2
sudo fuser -v -n tcp 80; sudo fuser -v 22/tcp
sudo fuser -v /tmp
sudo lsof -u alice
sudo lsof -i; sudo lsof -i :22
sudo netstat -tulpn; sudo ss -tulpn
nmap localhost
nmap -sU -p 53,68,123 localhost       # "requires root privileges"
sudo nmap -sU -p 53,68,123 localhost
nc -l 4444 &amp;
sudo ss -tlpn | grep 4444; nmap -p 4444 localhost; sudo fuser -v 4444/tcp
sudo fuser -k 4444/tcp
sudo systemctl disable --now apache2; nmap -p 80 localhost</code></pre>
</details>

**Check yourself:** `fuser` vs `lsof` – when would you reach for each? Why does `nmap -sU` need root? Why is "disable unused services" a security measure?

---

## Lab 6 – Who's logged in?

**Goal:** track login activity.

1. Open SSH sessions as alice and bob in other terminals.
2. 📘 Compare the output of `who`, `w` and `users`.
3. 📘 When was the system last booted?
4. 📘 Show the login history. Show only alice's logins. Show reboots.
5. Try to SSH in as bob three times with a **wrong** password. Show failed logins with `lastb`.
6. ➕ Find the same failures in the journal / `auth.log`.
7. ➕ Show every user's most recent login with `lastlog`.
8. Which files do `last` and `lastb` read? Look at them with `ls -l` – who can read them?

<details><summary>Solution</summary>
<pre><code>who; w; users
who -b; last reboot | head -3
last; last alice; last reboot
ssh bob@localhost        # wrong password ×3
sudo lastb | head
journalctl -u ssh --since "10 min ago" | grep -i fail
sudo grep -i 'failed password' /var/log/auth.log | tail
lastlog
ls -l /var/log/wtmp /var/log/btmp      # btmp is root-only – it can contain passwords typed into the username prompt</code></pre>
</details>

**Check yourself:** `who` vs `w` vs `last`? Why might `last` show nothing from two months ago?

---

## Lab 7 – Resource limits

**Goal:** stop one user exhausting the system (exam 110.1).

1. Show all limits for your shell. What's the max number of open files and user processes?
2. In a subshell, lower the open-files limit to 3 (just stdin, stdout and stderr) and run `ls`. What happens?
3. Try to raise the limit again in that subshell. Why can't you?
4. ➕ Give `bob` a hard limit of 50 processes in `/etc/security/limits.conf`. Log in as bob and check `ulimit -u`.

<details><summary>Solution</summary>
<pre><code>ulimit -a; ulimit -n; ulimit -u
bash -c 'ulimit -n 3; ls'          # can't open its shared libraries – error 24 = too many open files
bash -c 'ulimit -n 3; ulimit -n 1024'   # not allowed – ulimit -n sets the hard limit too; users can lower it, never raise it
echo 'bob  hard  nproc  50' | sudo tee -a /etc/security/limits.conf
ssh bob@localhost 'ulimit -u'                         # 50</code></pre>
</details>

**Check yourself:** Soft vs hard limit? Which file sets permanent per-user limits?

---

## Lab 8 – Super-daemons and TCP wrappers

**Goal:** configure xinetd and understand the hosts.allow / hosts.deny rules.

1. 📘 Look at `/etc/xinetd.conf` – what does it point to? List `/etc/xinetd.d/`.
2. 📘 Open `/etc/xinetd.d/daytime`. Which line turns the service off?
3. Enable the TCP **daytime** service (port 13), restart xinetd, and connect with `nc localhost 13`.
4. Confirm with `ss -tlpn` that **xinetd** – not a separate daemon – owns port 13.
5. Turn daytime off again.
6. ➕ List systemd's socket units – the modern replacement. Which socket does SSH use on your Ubuntu version?
7. 📘 Back up `/etc/hosts.allow` and `/etc/hosts.deny`. Write rules so that `sshd` is allowed **only** from `127.0.0.1` and the `192.168.1.` subnet, and everything else is denied.
8. Test the rules with `tcpdmatch` for clients `127.0.0.1`, `192.168.1.50` and `10.0.0.5`. Check the syntax with `tcpdchk -v`.
9. Remove the `ALL : ALL` line from hosts.deny and test `10.0.0.5` again. Explain the result.
10. Is your sshd actually built with TCP wrapper support? Check with `ldd`. Restore the original files.

<details><summary>Solution</summary>
<pre><code>cat /etc/xinetd.conf; ls /etc/xinetd.d/
cat /etc/xinetd.d/daytime                 # disable = yes
sudo sed -i.bak 's/disable\s*=\s*yes/disable = no/' /etc/xinetd.d/daytime
sudo systemctl restart xinetd; nc localhost 13
sudo ss -tlpn | grep ':13 '               # users:(("xinetd",…))
sudo mv /etc/xinetd.d/daytime.bak /etc/xinetd.d/daytime; sudo systemctl restart xinetd
systemctl list-sockets
sudo cp /etc/hosts.allow /etc/hosts.allow.orig; sudo cp /etc/hosts.deny /etc/hosts.deny.orig
echo 'sshd : 127.0.0.1 192.168.1.' | sudo tee -a /etc/hosts.allow
echo 'ALL : ALL' | sudo tee -a /etc/hosts.deny
tcpdmatch sshd 127.0.0.1; tcpdmatch sshd 192.168.1.50; tcpdmatch sshd 10.0.0.5   # granted, granted, denied
sudo tcpdchk -v
sudo sed -i '/^ALL : ALL$/d' /etc/hosts.deny; tcpdmatch sshd 10.0.0.5          # granted – no match anywhere = allowed
ldd /usr/sbin/sshd | grep libwrap || echo "sshd ignores hosts.allow/deny"
sudo cp /etc/hosts.allow.orig /etc/hosts.allow; sudo cp /etc/hosts.deny.orig /etc/hosts.deny</code></pre>
</details>

**Check yourself:** Put the three steps of TCP wrapper evaluation in order. inetd vs xinetd vs systemd sockets? Why do people use a firewall today instead?

---

## Lab 9 – OpenSSH server configuration

**Goal:** inspect and harden sshd.

⚠ On a remote machine (EC2), keep your current session open and open any new port in the security group **before** you change it.

1. 📘 List `/etc/ssh`. Which files are host keys, which are public, and what are their permissions?
2. Show the fingerprint of the Ed25519 host key. Compare it with the entry for localhost in your `~/.ssh/known_hosts` (`ssh-keygen -F localhost -l`).
3. 📘 Find the `Port`, `PermitRootLogin`, `PasswordAuthentication` and `X11Forwarding` settings. Show the settings sshd is **actually** using with `sshd -T`.
4. 📘 Change the port to `2222` using a drop-in file in `/etc/ssh/sshd_config.d/`. Test the config, apply it and connect with `ssh -p 2222`.
5. Allow only `alice` and your own user to log in with `AllowUsers`. Test that bob is refused. Where is the refusal logged?
6. 📘 Look at `/etc/ssh/ssh_config` – the **client** file. Create `~/.ssh/config` with a host alias `lab` for alice on localhost port 2222, then just run `ssh lab`.
7. Put port 22 back and remove `AllowUsers` (or keep them for Lab 15).

<details><summary>Solution</summary>
<pre><code>ls -l /etc/ssh                    # ssh_host_*_key = private (600), *.pub = public (644)
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub; ssh-keygen -F localhost -l
grep -Ei '^#?(port|permitrootlogin|passwordauthentication|x11forwarding)' /etc/ssh/sshd_config
sudo sshd -T | grep -Ei '^(port|permitrootlogin|passwordauthentication|x11forwarding)'
echo 'Port 2222' | sudo tee /etc/ssh/sshd_config.d/10-lab.conf
sudo sshd -t
sudo systemctl daemon-reload; sudo systemctl restart ssh.socket 2&gt;/dev/null; sudo systemctl restart ssh
ss -tlpn | grep 2222; ssh -p 2222 alice@localhost
echo "AllowUsers alice $USER" | sudo tee -a /etc/ssh/sshd_config.d/10-lab.conf
sudo sshd -t &amp;&amp; sudo systemctl restart ssh
ssh -p 2222 bob@localhost; journalctl -u ssh -n 5     # "not allowed because not listed in AllowUsers"
less /etc/ssh/ssh_config
cat &gt;&gt; ~/.ssh/config &lt;&lt; 'EOF'
Host lab
    HostName localhost
    User alice
    Port 2222
EOF
chmod 600 ~/.ssh/config; ssh lab
sudo rm /etc/ssh/sshd_config.d/10-lab.conf
sudo systemctl daemon-reload; sudo systemctl restart ssh.socket 2&gt;/dev/null; sudo systemctl restart ssh</code></pre>
<p>Remove the <code>Port 2222</code> line from <code>~/.ssh/config</code> afterwards, or the <code>lab</code> alias will stop working.</p>
</details>

**Check yourself:** `sshd_config` vs `ssh_config`? Why test with `sshd -t` before restarting? Is a non-standard port real security?

---

## Lab 10 – Key-based login

**Goal:** set up passwordless SSH the course way and the easy way, and break it on purpose.

1. 📘 Generate an **RSA** key pair (4096 bits) **with a passphrase** – not as root. Look at the permissions of both files.
2. 📘 The course way: `scp` the public key to alice's home, SSH in with her password, append it to `~/.ssh/authorized_keys`, and fix the permissions. Log out and back in – what do you get asked for now?
3. 📘 Load the key into `ssh-agent` with `ssh-add` so you type the passphrase once. Log in again – no prompt at all.
4. The easy way: generate an **Ed25519** key and install it for **bob** with `ssh-copy-id`.
5. Look at your `~/.ssh/known_hosts`. Remove localhost's entry with `ssh-keygen -R` and reconnect – what are you asked?
6. **Break it:** as alice, `chmod 777 ~/.ssh`. Try a key login – what happens? Find the reason in the journal. Fix it.
7. **Break it again:** use `>` instead of `>>` to add a key to alice's authorized_keys – what did you lose?
8. ➕ Make the server key-only: set `PasswordAuthentication no` in a drop-in, restart, and show that a user without a key is refused. ⚠ Confirm your key works first. Undo it afterwards.
9. Use `ssh -v` on a login and find the line where the key is accepted.

<details><summary>Solution</summary>
<pre><code>ssh-keygen -t rsa -b 4096                # Enter for default file, then a passphrase
ls -l ~/.ssh/id_rsa ~/.ssh/id_rsa.pub    # 600 and 644
scp ~/.ssh/id_rsa.pub alice@localhost:~
ssh alice@localhost
mkdir -p ~/.ssh &amp;&amp; chmod 700 ~/.ssh
cat ~/id_rsa.pub &gt;&gt; ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys; rm ~/id_rsa.pub; exit
ssh alice@localhost                      # asks for the key's passphrase, not alice's password
eval "$(ssh-agent)"; ssh-add; ssh-add -l
ssh alice@localhost                      # straight in
ssh-keygen -t ed25519; ssh-copy-id -i ~/.ssh/id_ed25519.pub bob@localhost; ssh bob@localhost
cat ~/.ssh/known_hosts; ssh-keygen -R localhost; ssh alice@localhost   # "authenticity of host can't be established"
ssh alice@localhost 'chmod 777 ~/.ssh'
ssh alice@localhost                      # falls back to a password prompt
journalctl -u ssh -n 10 | grep -i 'bad ownership'
ssh alice@localhost 'chmod 700 ~/.ssh'   # (log in with her password)
echo 'PasswordAuthentication no' | sudo tee /etc/ssh/sshd_config.d/20-keysonly.conf
sudo sshd -t &amp;&amp; sudo systemctl restart ssh
ssh -o PubkeyAuthentication=no alice@localhost     # Permission denied (publickey)
sudo rm /etc/ssh/sshd_config.d/20-keysonly.conf; sudo systemctl restart ssh
ssh -v alice@localhost 2&gt;&amp;1 | grep -i 'accepted\|authenticated'</code></pre>
<p>Step 7: <code>&gt;</code> overwrites the file, so every other key in it is gone – always append with <code>&gt;&gt;</code> (or use <code>ssh-copy-id</code>).</p>
</details>

**Check yourself:** Which key goes where – client and server? What do `ssh-agent` and `ssh-add` save you from? What should the permissions of `~/.ssh`, `authorized_keys` and a private key be?

---

## Lab 11 – SSH tunnels

**Goal:** carry other traffic through an SSH connection.

Make sure `apache2` is running for this lab: `sudo systemctl start apache2`.

1. 📘 Check that `X11Forwarding yes` is set on the server. Find `ForwardX11` in the client's `ssh_config`.
2. 📘 (Desktop install) Run a GUI program as alice through SSH with `ssh -X`: `xeyes`, `xclock` or `gedit`. Check `echo $DISPLAY` inside the session.
3. Try the same with lowercase `ssh -x` – what happens?
4. 📘 **Local forward:** forward your local port 8080 to port 80 through an SSH session, then `curl localhost:8080`.
5. Imagine port 80 is firewalled from the outside world. Why is a local forward useful for reaching a service that only listens on the server's localhost (e.g. a database admin page)?
6. ➕ **Background tunnel:** set up the same forward with `-N -f`, use it, then find and kill it.
7. ➕ **Dynamic (SOCKS) proxy:** start `ssh -D 1080`, then `curl --socks5 localhost:1080 http://localhost`.
8. ➕ **Remote forward:** with `-R`, make the server's port 9090 lead back to your port 80.

<details><summary>Solution</summary>
<pre><code>sudo sshd -T | grep -i x11forwarding; grep -i forwardx11 /etc/ssh/ssh_config
ssh -X alice@localhost
echo $DISPLAY; xeyes &amp;                  # localhost:10.0 – an X11 tunnel display
exit
ssh -x alice@localhost 'xeyes'          # "Can't open display" – -x disables forwarding
ssh -L 8080:localhost:80 alice@localhost      # leave open; in another terminal:
curl -s localhost:8080 | head -5
ssh -N -f -L 8080:localhost:80 alice@localhost
curl -sI localhost:8080; pgrep -af 'ssh -N'; pkill -f 'ssh -N -f -L 8080'
ssh -N -f -D 1080 alice@localhost; curl -sI --socks5 localhost:1080 http://localhost; pkill -f 'ssh -N -f -D 1080'
ssh -N -f -R 9090:localhost:80 alice@localhost; curl -sI localhost:9090; pkill -f 'ssh -N -f -R 9090'</code></pre>
<p>A local forward lets you reach services that are firewalled or bound only to the server's <code>127.0.0.1</code>, encrypted, without opening any new port to the internet.</p>
</details>

**Check yourself:** Which two settings enable X11 forwarding, and on which machines? `-L` vs `-R` vs `-D`?

---

## Lab 12 – GPG encryption

**Goal:** encrypt a file for another user and have them decrypt it.

Tip: do alice's steps in a proper SSH session (`ssh -t alice@localhost`), not `sudo -u`, so the passphrase prompt works. If it still complains, run `export GPG_TTY=$(tty)`.

1. 📘 Generate a GPG key pair for yourself with `gpg --gen-key`. Then try `gpg --full-generate-key` to see the extra choices (type, size, expiry – note the warning for `0`).
2. 📘 List your public and secret keys. Where are they stored?
3. Generate a key for alice too (in her session).
4. 📘 Alice exports her public key to `alice.pub`. Copy it to yourself with `scp` and **import** it. Check her fingerprint.
5. 📘 Create `secret.txt` and encrypt it **for alice**. Look at the `.gpg` file – is it readable?
6. Copy `secret.txt.gpg` to alice. She decrypts it to `secret-decrypted.txt` with `--output` and `--decrypt`.
7. Can **you** decrypt the file you just encrypted for alice? Why not? Re-encrypt it so both of you can (`-r` twice).
8. ➕ Encrypt with `-a` (ASCII armour) and look at the result.
9. ➕ Symmetric encryption: encrypt `secret.txt` with just a passphrase (`-c`), and decrypt it.

<details><summary>Solution</summary>
<pre><code>gpg --gen-key                       # real name, email, passphrase
gpg --full-generate-key             # explore, then Ctrl-C if you don't want a second key
gpg --list-keys; gpg --list-secret-keys; ls ~/.gnupg
ssh -t alice@localhost 'gpg --gen-key'
ssh -t alice@localhost 'gpg --export -a alice &gt; ~/alice.pub'
scp alice@localhost:~/alice.pub ~/seclabs/; gpg --import ~/seclabs/alice.pub; gpg --fingerprint alice
cd ~/seclabs; echo "The launch code is 1234" &gt; secret.txt
gpg -e -r alice secret.txt          # trust warning: answer y (or sign her key first)
cat secret.txt.gpg | head -c 200; echo
scp secret.txt.gpg alice@localhost:~
ssh -t alice@localhost 'gpg --output secret-decrypted.txt --decrypt secret.txt.gpg &amp;&amp; cat secret-decrypted.txt'
gpg --decrypt secret.txt.gpg        # "No secret key" – only alice's private key can open it
gpg -e -r alice -r &lt;YOUR_NAME&gt; secret.txt
gpg -e -a -r alice secret.txt; cat secret.txt.asc
gpg -c secret.txt; gpg --output plain.txt --decrypt secret.txt.gpg</code></pre>
</details>

**Check yourself:** Whose key do you use to encrypt a file for alice? What does GPG actually encrypt with the public key? What's `-a` for?

---

## Lab 13 – GPG signing and revocation

**Goal:** prove who wrote a file, and retire a compromised key.

1. ➕ Clear-sign a text file and look at it. Verify it.
2. ➕ Make a detached signature for `secret.txt`. Verify it, then change one character in `secret.txt` and verify again.
3. Export **your** public key and give it to alice. She imports it and verifies your signature.
4. 📘 Create a revocation certificate for your key and save it as `revoke.asc`. Where did GPG already store one automatically?
5. 📘 On a **throwaway** key (create one with `gpg --quick-generate-key throwaway`), import its revocation certificate and list the key – what's changed?
6. Delete the throwaway key (secret first, then public).

<details><summary>Solution</summary>
<pre><code>cd ~/seclabs; echo "Signed by me" &gt; note.txt
gpg --clearsign note.txt; cat note.txt.asc; gpg --verify note.txt.asc
gpg --detach-sign secret.txt; gpg --verify secret.txt.sig secret.txt   # Good signature
echo x &gt;&gt; secret.txt; gpg --verify secret.txt.sig secret.txt           # BAD signature
gpg --export -a &lt;YOUR_NAME&gt; &gt; me.pub; scp me.pub note.txt.asc alice@localhost:~
ssh -t alice@localhost 'gpg --import me.pub &amp;&amp; gpg --verify note.txt.asc'
gpg --list-keys --keyid-format long          # find your key ID
gpg --output revoke.asc --gen-revoke &lt;KEY_ID&gt;
ls ~/.gnupg/openpgp-revocs.d/
gpg --quick-generate-key throwaway
gpg --list-keys throwaway                    # note its key ID
gpg --output throwaway-revoke.asc --gen-revoke &lt;THROWAWAY_KEY_ID&gt;
gpg --import throwaway-revoke.asc; gpg --list-keys throwaway   # [revoked]
gpg --delete-secret-keys throwaway; gpg --delete-keys throwaway</code></pre>
</details>

**Check yourself:** What does a signature prove that encryption doesn't? Why make the revocation certificate on the day you create the key?

---

## Lab 14 – AWS key pairs (optional)

**Goal:** apply the SSH key rules to EC2. See also the *Lab 2 EC2 Cheat Sheet*.

1. In the console, create a key pair in your usual region and download the `.pem`.
2. Try `ssh -i` with the file **before** fixing its permissions – read the error. Fix it (`chmod 400` on Linux, `icacls` on Windows) and connect.
3. Switch to another region and launch-wizard an instance – is your key pair in the list?
4. ➕ **Import** your own Ed25519 public key as a key pair in that region instead (EC2 → Key Pairs → Actions → Import key pair).
5. On the instance, look at `~/.ssh/authorized_keys` – what's in it?
6. Apply Lab 9's hardening to the instance (key-only login, root login off). ⚠ Keep your session open and test from a second one.

<details><summary>Solution</summary>
<pre><code>ssh -i ~/&lt;NAME&gt;.pem ubuntu@&lt;PUBLIC_IP&gt;     # "UNPROTECTED PRIVATE KEY FILE!" – permissions too open
chmod 400 ~/&lt;NAME&gt;.pem
ssh -i ~/&lt;NAME&gt;.pem ubuntu@&lt;PUBLIC_IP&gt;
cat ~/.ssh/id_ed25519.pub                  # paste this into "Import key pair"
cat ~/.ssh/authorized_keys                 # on the instance: the public half of your key pair</code></pre>
<p>Key pairs are regional – the original key won't be listed in the other region until you import a public key there.</p>
</details>

---

## Lab 15 – Capstone challenges

No step-by-step this time – just the brief.

### Challenge A – Harden this box

- Create an admin user `opsadmin` with sudo rights; `alice` gets sudo for `systemctl` commands only.
- Passwords expire every 60 days with a 7-day warning for `alice` and `bob`.
- SSH: key-only for everyone, no root login, only `opsadmin` and `alice` allowed, on port 2222. Prove each rule with a test that **fails** as expected.
- Only ports you can justify are listening (`ss -tulpn` + `nmap`). Disable the rest.
- Save a SUID/SGID baseline and a script that reports changes.
- Resource limit: `bob` can run at most 100 processes.

### Challenge B – Audit report

Write `~/seclabs/audit.sh` that prints, with headings:

1. Who's logged in now and the last 10 logins.
2. Failed login attempts in the last 24 hours.
3. Listening ports with their programs.
4. Changes to SUID/SGID files since the baseline.
5. Members of the `sudo` group and the contents of `/etc/sudoers.d/`.
6. Accounts with an empty password field in shadow (`sudo awk -F: '$2==""' /etc/shadow`).
7. Whether `/etc/nologin` exists.

Then save its output, encrypted for alice with GPG and signed by you, ready to "send".

### Challenge C – Incident drill

Have someone (or past-you, with notes hidden) do one of these, then find it using only this course's tools:

1. Add a SUID copy of a binary somewhere under `/usr/local`.
2. Leave a `nc -l` listener running on a high port.
3. Add an unknown key to `alice`'s `authorized_keys`.
4. Put `bob` in the sudo group.
5. Create `/etc/nologin`.
6. Generate repeated failed SSH logins.

### Challenge D – Encrypted backup

Create a dated, compressed tar of `/etc` and pipe it straight into GPG (encrypted for yourself), without ever writing the unencrypted archive to disk. Then restore one file from it.

<details><summary>Possible answer to Challenge D</summary>
<pre><code>sudo tar -czf - /etc | gpg -e -r &lt;YOUR_NAME&gt; -o etc-$(date +%F).tar.gz.gpg
gpg -d etc-*.tar.gz.gpg | tar -xzf - etc/hostname
cat etc/hostname</code></pre>
</details>

---

## Cleanup

```bash
sudo rm -f /etc/sudoers.d/bob /etc/sudoers.d/alice /etc/nologin /usr/local/bin/myid
sudo rm -f /etc/ssh/sshd_config.d/10-lab.conf /etc/ssh/sshd_config.d/20-keysonly.conf
sudo sshd -t && sudo systemctl daemon-reload && sudo systemctl restart ssh
sudo cp /etc/hosts.allow.orig /etc/hosts.allow 2>/dev/null; sudo cp /etc/hosts.deny.orig /etc/hosts.deny 2>/dev/null
sudo sed -i '/^bob  hard  nproc/d' /etc/security/limits.conf
sudo systemctl disable --now xinetd apache2
sudo gpasswd -d alice sudo 2>/dev/null
sudo userdel -r alice; sudo userdel -r bob
```

> Or roll back to the VM snapshot you took in Lab 0. Your own `~/.ssh` keys and `~/.gnupg` keys are kept – delete them yourself if they were only for practice.

