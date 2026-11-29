# Ubuntu Practice Labs

Hands-on exercises for a **plain Ubuntu install** (VM or EC2), covering everything from the course so far: command-line basics, text tools, permissions, processes, hardware and boot, packages, partitions, filesystems, LVM, quotas, observability and preventive maintenance.

> **How to use this**
>
> - Try each task **before** opening the *Solution* box.
> - Each lab ends with **Check yourself** questions – answer them without looking.
> - 📘 = exam topic · ⚠ = take care · `<CAPS>` = replace with your own value.
> - All the disk labs use **loop devices** – files that pretend to be disks – so your real disk is never touched.
> - ⚠ **Take a VM snapshot first** (or an EBS snapshot on AWS). If you break something, roll back and go again – that's half the learning.

## Progress

- [ ] 0 – Setup
- [ ] 1 – Navigation and file management
- [ ] 2 – The shell, variables, help and aliases
- [ ] 3 – Text processing
- [ ] 4 – Regex and grep
- [ ] 5 – Streams, pipes and xargs
- [ ] 6 – Finding files and links
- [ ] 7 – Users, permissions and ownership
- [ ] 8 – Archives and backups
- [ ] 9 – Processes, signals and jobs
- [ ] 10 – vi / vim
- [ ] 11 – Hardware, kernel and modules
- [ ] 12 – Boot, systemd and logs
- [ ] 13 – Packages and shared libraries
- [ ] 14 – Partitions and filesystems (loop devices)
- [ ] 15 – Mounting and fstab
- [ ] 16 – Filesystem maintenance and repair
- [ ] 17 – LVM
- [ ] 18 – Quotas
- [ ] 19 – Observability and performance
- [ ] 20 – Preventive maintenance
- [ ] 21 – Capstone challenges
- [ ] Cleanup

---

## Lab 0 – Setup

Install the tools used in these labs:

```bash
sudo apt update
sudo apt install -y sysstat smartmontools quota tmux screen vim tree gdisk \
  xfsprogs btrfs-progs dosfstools lvm2 plocate stress-ng lsof psmisc
```

Create a working folder:

```bash
mkdir -p ~/labs && cd ~/labs
```

Optional – for Lab 19's perf section:

```bash
sudo apt install -y linux-tools-common linux-tools-$(uname -r)
```

---

## Lab 1 – Navigation and file management

**Goal:** move around the filesystem and create, copy, move and delete files.

1. Print where you are, then go to `/`, then `/var/log`, then back to the previous directory, then home.
2. In `~/labs`, create `project/src`, `project/docs` and `project/tmp` in **one** command.
3. Create three empty files `a.txt b.txt c.txt` in `project/src` in one command.
4. Create a hidden file `.secret` in `project`. List it.
5. Show `project` as a tree.
6. Copy `project/src` to `project/src-backup` (with its contents).
7. Rename `a.txt` to `alpha.txt`, then move it into `docs`.
8. Try `rmdir project/src-backup`. Why does it fail? Remove it properly.
9. Show the size, inode number and timestamps of `b.txt` in one command.
10. What *type* of file is `/bin/ls`? And `/etc/passwd`?

<details><summary>Solution</summary>
<pre><code>pwd; cd /; cd /var/log; cd -; cd
cd ~/labs
mkdir -p project/{src,docs,tmp}
touch project/src/{a,b,c}.txt
touch project/.secret; ls -la project
tree -a project
cp -r project/src project/src-backup
mv project/src/a.txt project/src/alpha.txt
mv project/src/alpha.txt project/docs/
rmdir project/src-backup        # fails – not empty
rm -r project/src-backup
stat project/src/b.txt
file /bin/ls /etc/passwd</code></pre>
</details>

**Check yourself:** What do `.` and `..` mean? What does `cd -` do? Why does `touch` on an existing file not empty it?

---

## Lab 2 – The shell, variables, help and aliases

**Goal:** use variables, the environment, man pages and aliases.

1. Which shell are you running? List the shells installed on the system.
2. Set a variable `COURSE=LPIC1`. Echo it. Start a child shell (`bash`) and echo it again – what happens? Exit, `export` it, and try again.
3. Compare the output of `set`, `env` and `export -p` – which shows shell-only variables?
4. Show your `PATH`. Add `~/labs/bin` to the end of it for this session.
5. 📘 For `ls`, `cd` and `passwd`: use `type`, `which` and `whereis`. Why does `which cd` print nothing?
6. 📘 Open the man page for `passwd` in **section 5** (the file format, not the command). Search all man page descriptions for "partition".
7. Show your last 20 commands. Re-run the 5th most recent one with `!`.
8. Copy your course `.bash_aliases` file to `~/.bash_aliases`, load it without logging out, and list your aliases.
9. Make `ll` an alias for `ls -alF` if it isn't already. Run the *real* `ls` while bypassing any alias.

---

<details><summary>Solution</summary>
<pre><code>echo $SHELL; echo $0; cat /etc/shells
COURSE=LPIC1; echo $COURSE
bash; echo $COURSE; exit       # empty – not exported
export COURSE; bash; echo $COURSE; exit
set | less; env | less; export -p | less   # set shows everything incl. shell-only vars
echo $PATH; export PATH="$PATH:$HOME/labs/bin"
type ls cd passwd; which ls passwd; whereis ls passwd
# which only searches PATH – cd is a shell builtin, not a file
man 5 passwd
man -k partition      # same as apropos partition
history 20; !&lt;NUMBER&gt;
cp "&lt;PATH_TO&gt;/.bash_aliases" ~/.bash_aliases
source ~/.bash_aliases; alias
alias ll='ls -alF'
\ls       # or: command ls</code></pre>
</details>

**Check yourself:** What's the difference between a shell variable and an environment variable? What are man sections 1, 5 and 8?

---

## Lab 3 – Text processing

**Goal:** slice, sort, count and transform text.

Setup:

```bash
cd ~/labs && cp /etc/passwd users.txt
```

1. Show the first 5 and last 3 lines of `users.txt`.
2. Count lines, words and characters.
3. 📘 Print only the usernames (field 1, `:` separated).
4. Print username and shell (fields 1 and 7). Sort by shell.
5. How many users use each shell? (Hint: `cut | sort | uniq -c | sort -rn`.)
6. Number the lines with `nl`.
7. Convert the whole file to UPPER CASE with `tr`.
8. 📘 With `sed`, replace `/bin/bash` with `/bin/zsh` on screen only. Then do it **in the file**, keeping a backup.
9. 📘 With `sed`, delete lines 1–10 (on screen only). Print only lines 5–8.
10. Split `users.txt` into files of 10 lines each. Join them back together with `cat`.
11. Take an `md5sum` and a `sha256sum` of `users.txt`. Change one character – does the hash change?
12. Show the first 64 bytes of `/bin/ls` with `od -c` – spot the `ELF` header.

<details><summary>Solution</summary>
<pre><code>head -n 5 users.txt; tail -n 3 users.txt
wc users.txt
cut -d: -f1 users.txt
cut -d: -f1,7 users.txt | sort -t: -k2
cut -d: -f7 users.txt | sort | uniq -c | sort -rn
nl users.txt
tr 'a-z' 'A-Z' &lt; users.txt
sed 's#/bin/bash#/bin/zsh#' users.txt
sed -i.bak 's#/bin/bash#/bin/zsh#' users.txt   # backup = users.txt.bak
sed '1,10d' users.txt
sed -n '5,8p' users.txt
split -l 10 users.txt part_; ls part_*; cat part_* &gt; joined.txt
md5sum users.txt; sha256sum users.txt
od -c /bin/ls | head -4</code></pre>
</details>

**Check yourself:** Why does `sort | uniq -c` need the `sort` first? What does the `g` flag do in `sed 's/a/b/g'`?

---

## Lab 4 – Regex and grep

**Goal:** search text with basic and extended regular expressions.

Use `users.txt` from Lab 3 (or `/etc/passwd`).

1. 📘 Show lines containing `root`, with line numbers.
2. Count lines that do **not** contain `nologin`.
3. Lines that **start** with `s`. Lines that **end** with `bash`.
4. 📘 Lines containing `bash` **or** `sh$` – once with `grep -E`, once with basic regex.
5. Usernames that are exactly 3 characters long.
6. Lines with a UID (field 3) of 1000 or more. (Hint: `^[^:]*:[^:]*:[0-9]{4,}:`.)
7. Search case-insensitively for `ERROR` in all files under `/var/log` (ignore permission errors).
8. 📘 Search for the literal string `a.b*` – compare `grep` with `grep -F`.
9. Put the words `root`, `daemon` and `www-data` in `patterns.txt` and search with `grep -f`.
10. Show only the matched part (not the whole line) for every IP-like string in `/etc/hosts`.

<details><summary>Solution</summary>
<pre><code>grep -n root users.txt
grep -vc nologin users.txt
grep '^s' users.txt; grep 'bash$' users.txt
grep -E 'bash|sh$' users.txt
grep 'bash\|sh$' users.txt
grep -E '^[^:]{3}:' users.txt
grep -E '^[^:]*:[^:]*:[0-9]{4,}:' users.txt
sudo grep -ri error /var/log 2&gt;/dev/null | less
echo 'xa.b*y axxbbby' &gt; lit.txt
grep 'a.b*' lit.txt      # regex – matches more than you meant
grep -F 'a.b*' lit.txt   # literal
printf 'root\ndaemon\nwww-data\n' &gt; patterns.txt; grep -f patterns.txt users.txt
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' /etc/hosts</code></pre>
</details>

**Check yourself:** What do `^`, `$`, `.`, `*`, `[^ ]` and `{n,}` mean? Which characters need escaping in BRE but not in ERE?

---

## Lab 5 – Streams, pipes and xargs

**Goal:** control stdin (0), stdout (1) and stderr (2).

1. 📘 Run `ls /etc /nonexistent`. Send only the output to `out.txt` and only the errors to `err.txt`.
2. Send both to `all.txt`. Then throw both away.
3. Append today's date to `log.txt` three times. Show it.
4. Use `tee` to show `ls -l /etc` on screen **and** save it to `etc.txt`.
5. Count the files in `/etc` that end in `.conf` using a pipe.
6. Use a here-document to create `notes.txt` with three lines.
7. 📘 Use `find` + `xargs` to run `wc -l` on every `.txt` file in `~/labs`.
8. Create a file with a space in its name (`my file.txt`). Make step 7 work safely for it (`-print0` / `-0`).
9. Use `xargs -I {}` to copy every `.txt` file to `project/tmp/` with `.bak` added to the name.
10. Use `xargs -p` to delete the `part_*` files from Lab 3, confirming each one.

<details><summary>Solution</summary>
<pre><code>ls /etc /nonexistent &gt; out.txt 2&gt; err.txt
ls /etc /nonexistent &gt; all.txt 2&gt;&amp;1      # or: &amp;&gt; all.txt
ls /etc /nonexistent &gt; /dev/null 2&gt;&amp;1
date &gt;&gt; log.txt; date &gt;&gt; log.txt; date &gt;&gt; log.txt; cat log.txt
ls -l /etc | tee etc.txt
ls /etc | grep '\.conf$' | wc -l
cat &lt;&lt; EOF &gt; notes.txt
line one
line two
line three
EOF
find ~/labs -name '*.txt' | xargs wc -l
touch ~/labs/'my file.txt'
find ~/labs -name '*.txt' -print0 | xargs -0 wc -l
find ~/labs -maxdepth 1 -name '*.txt' | xargs -I {} cp {} ~/labs/project/tmp/{}.bak   # fails – {} is a full path
find ~/labs -maxdepth 1 -name '*.txt' -printf '%f\n' | xargs -I {} cp ~/labs/{} ~/labs/project/tmp/{}.bak
ls part_* | xargs -p rm</code></pre>
<p>The first <code>-I {}</code> line deliberately fails – read the error and work out why the second one fixes it.</p>
</details>

**Check yourself:** Why is the order in `> file 2>&1` important? What does `2>&1 > file` do instead?

---

## Lab 6 – Finding files and links

**Goal:** find files by name, size, age and permission; understand hard and soft links.

1. 📘 Find all `.conf` files under `/etc` (hide permission errors).
2. Files over 50 MB anywhere on the system.
3. Files in your home directory changed in the last 24 hours.
4. 📘 Every SUID program under `/usr/bin`.
5. Empty files under `~/labs`. Delete them with `find … -delete` (check first without `-delete`!).
6. 📘 Update the locate database, then `locate` `sshd_config`. Create a new file and try to `locate` it – why can't you?
7. In `~/labs`, create `original.txt` containing "hello". Make a **hard link** `hard.txt` and a **symlink** `soft.txt`.
8. 📘 Compare their inode numbers and link counts with `ls -li`.
9. Delete `original.txt`. Which link still works? `cat` both.
10. Try to hard-link a directory, and to hard-link across filesystems (`/tmp` → `/dev/shm`). What happens?

<details><summary>Solution</summary>
<pre><code>find /etc -name '*.conf' 2&gt;/dev/null
sudo find / -type f -size +50M 2&gt;/dev/null
find ~ -type f -mtime -1
find /usr/bin -perm -4000
find ~/labs -type f -empty; find ~/labs -type f -empty -delete
sudo updatedb; locate sshd_config
touch ~/labs/brandnew; locate brandnew     # not found until updatedb runs again
cd ~/labs; echo hello &gt; original.txt
ln original.txt hard.txt; ln -s original.txt soft.txt
ls -li original.txt hard.txt soft.txt      # hard = same inode, count 2; soft = own inode
rm original.txt; cat hard.txt; cat soft.txt   # hard works; soft is dangling
ln /etc hardetc                  # hard link not allowed for directory
touch /tmp/x; ln /tmp/x /dev/shm/x   # invalid cross-device link</code></pre>
</details>

**Check yourself:** Why can a symlink cross filesystems but a hard link can't? When is a file's data actually freed?

---

## Lab 7 – Users, permissions and ownership

**Goal:** read and set permissions, ownership, umask and special bits.

1. Create users `alice` and `bob` and a group `devs`. Add both to `devs`.
2. Create `/srv/shared`, owned by `root:devs`.
3. 📘 Set it to `rwxrwx---` using **octal**, then check with `ls -ld` and `stat -c '%a %A'`.
4. 📘 As `alice`, create a file in `/srv/shared`. As `bob`, delete it. Should bob be able to?
5. 📘 Add the **sticky bit** so users can only delete their own files. Repeat step 4.
6. 📘 Add **SGID** to the directory. Create a new file as `alice` – what group owns it?
7. Using **symbolic** mode: remove write for group, add execute for user, make others read-only on a test file.
8. 📘 Show your `umask`. Set it to `027`, create a file and a directory – what permissions do they get? Work it out before checking.
9. Look at `/usr/bin/passwd` and `/tmp` – spot the SUID and sticky bits.
10. Change owner and group of `~/labs/project` recursively to `alice:devs`, then change it back.

<details><summary>Solution</summary>
<pre><code>sudo useradd -m -s /bin/bash alice; sudo useradd -m -s /bin/bash bob
sudo groupadd devs; sudo usermod -aG devs alice; sudo usermod -aG devs bob
sudo mkdir /srv/shared; sudo chown root:devs /srv/shared
sudo chmod 770 /srv/shared; ls -ld /srv/shared; stat -c '%a %A' /srv/shared
sudo -u alice touch /srv/shared/alice.txt
sudo -u bob rm /srv/shared/alice.txt     # works – group has write on the directory
sudo chmod 1770 /srv/shared              # or: chmod +t
sudo -u alice touch /srv/shared/alice.txt
sudo -u bob rm /srv/shared/alice.txt     # Operation not permitted
sudo chmod 3770 /srv/shared              # SGID + sticky
sudo -u alice touch /srv/shared/new.txt; ls -l /srv/shared   # group = devs
touch t.txt; chmod g-w,u+x,o=r t.txt; ls -l t.txt
umask; umask 027; touch u.txt; mkdir u.dir; ls -ld u.txt u.dir   # 640 and 750
ls -l /usr/bin/passwd; ls -ld /tmp       # rwsr-xr-x and rwxrwxrwt
sudo chown -R alice:devs ~/labs/project; sudo chown -R $USER:$USER ~/labs/project</code></pre>
</details>

**Check yourself:** What are the octal values of SUID, SGID and sticky? Why do directories need `x` to be entered? Where is the default umask set?

---

## Lab 8 – Archives and backups

**Goal:** create, list and extract archives; copy raw data with `dd`.

1. 📘 Create a gzip-compressed tar of `~/labs/project` named `project-<DATE>.tar.gz` (use `$(date +%F)`).
2. List its contents without extracting.
3. Extract it into `~/labs/restore` (use `-C`).
4. Create the same archive with bzip2 and xz – compare the sizes.
5. 📘 Add a file to an **uncompressed** tar with `-r`. Why can't you do that to a `.tar.gz`?
6. 📘 Use `find` + `cpio` to archive all `.txt` files in `~/labs`, then extract them somewhere else.
7. 📘 Use `dd` to create a 10 MB file of zeros and a 1 MB file of random data.
8. Compress a file with `gzip`, then decompress with `gunzip`. Keep the original with `-k`.

<details><summary>Solution</summary>
<pre><code>cd ~/labs
tar -czvf project-$(date +%F).tar.gz project
tar -tzvf project-*.tar.gz
mkdir restore; tar -xzvf project-*.tar.gz -C restore
tar -cjf project.tar.bz2 project; tar -cJf project.tar.xz project; ls -lh project.tar.*
tar -cf plain.tar project; tar -rf plain.tar notes.txt; tar -tf plain.tar
# compressed archives can't be appended to – decompress, append, recompress
find . -maxdepth 1 -name '*.txt' | cpio -ov &gt; txt.cpio
mkdir cpio-out; cd cpio-out; cpio -idv &lt; ../txt.cpio; cd ..
dd if=/dev/zero of=zero.img bs=1M count=10
dd if=/dev/urandom of=random.img bs=1M count=1
gzip -k notes.txt; ls notes.txt*; gunzip -f notes.txt.gz</code></pre>
</details>

**Check yourself:** What do `c t x z j J v f` mean in tar? Which tar flag must come last and why? (`f` – it takes the file name.)

---

## Lab 9 – Processes, signals and jobs

**Goal:** inspect, control and prioritise processes.

1. Show memory in human units; show uptime and load average.
2. 📘 List all processes in BSD style and in UNIX style. Show the top 5 by CPU and the top 5 by memory with `ps -eo … --sort`.
3. In `top`: sort by memory (`M`), by CPU (`P`), show per-CPU (`1`), then quit.
4. 📘 Start `sleep 600` in the background, start another in the foreground and suspend it (`Ctrl-Z`). List jobs. Bring one to the foreground, send the other to run in the background.
5. 📘 Find the PIDs of your `sleep`s with `pgrep -a`. Kill one with SIGTERM (15) by PID, the rest with `pkill`.
6. 📘 List all signals. Start `sleep 600 &`, then **stop** it with SIGSTOP and **continue** it with SIGCONT. Watch its state in `ps` (`T` vs `S`).
7. 📘 Start `nice -n 10 sleep 600 &`. Check its NI value. `renice` it to 15. Try to renice it to -5 without sudo – what happens?
8. Run `nohup sleep 600 &`, log out, log back in – is it still running?
9. Start a `tmux` session called `lab`, run `top` in it, detach (`Ctrl-b d`), list sessions, re-attach. Do the same with `screen` (`Ctrl-a d`, `screen -r`).
10. Start `stress-ng --cpu 1 --timeout 60s &` and watch it in `top`. Renice it to 19 while it runs.

<details><summary>Solution</summary>
<pre><code>free -h; uptime
ps aux; ps -ef
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -6
ps -eo pid,comm,%cpu,%mem --sort=-%mem | head -6
top
sleep 600 &amp;
sleep 600                  # then Ctrl-Z
jobs; fg %1                # Ctrl-Z again, then:
bg %1; jobs
pgrep -a sleep; kill &lt;PID&gt;; pkill sleep
kill -l
sleep 600 &amp;
kill -STOP $!; ps -o pid,stat,comm -p $!
kill -CONT $!; ps -o pid,stat,comm -p $!
nice -n 10 sleep 600 &amp;
ps -o pid,ni,comm -p $!
renice -n 15 -p $!; renice -n -5 -p $!    # Permission denied – lowering needs root
nohup sleep 600 &amp;
tmux new -s lab; tmux ls; tmux attach -t lab
screen -S lab; screen -ls; screen -r lab
stress-ng --cpu 1 --timeout 60s &amp; sudo renice -n 19 -p $(pgrep -n stress-ng)</code></pre>
</details>

**Check yourself:** SIGTERM vs SIGKILL vs SIGHUP? What does a load average of 2.0 mean on a 2-CPU vs a 1-CPU machine? Nice range and which end is "nicer"?

---

## Lab 10 – vi / vim

**Goal:** edit files confidently in vi.

Setup: `cp /etc/services ~/labs/services.txt && vim ~/labs/services.txt`

1. 📘 Move: `gg`, `G`, `0`, `$`, `w`, `b`, `:50` (go to line 50).
2. Turn on line numbers and syntax colour.
3. 📘 Search for `ssh`, jump to the next match (`n`) and previous (`N`).
4. 📘 Delete a line (`dd`), undo (`u`), redo (`Ctrl-r`).
5. Copy 3 lines (`3yy`) and paste them below (`p`).
6. Insert text at the start of a line (`I`), at the end (`A`), open a new line below (`o`).
7. 📘 Replace every `tcp` with `TCP` in the whole file.
8. Save as a new file `services2.txt` without leaving vim. Quit without saving changes to the original.
9. Create `~/.vimrc` with `syntax on`, `set number` and `set tabstop=4`. Re-open a file to check.

<details><summary>Solution</summary>
<pre><code>gg  G  0  $  w  b  :50
:set number     :syntax on
/ssh   n   N
dd   u   Ctrl-r
3yy  p
I    A    o      (Esc to return to normal mode)
:%s/tcp/TCP/g
:w ~/labs/services2.txt
:q!</code></pre>
<pre><code>printf 'syntax on\nset number\nset tabstop=4\n' &gt; ~/.vimrc</code></pre>
</details>

**Check yourself:** Name vi's modes. What's the difference between `:wq`, `:x` and `ZZ`? Between `:q` and `:q!`?

---

## Lab 11 – Hardware, kernel and modules

**Goal:** inspect hardware via `/proc`, `/sys` and `/dev`; load and unload modules.

1. 📘 Show CPU info three ways: `lscpu`, `/proc/cpuinfo`, `nproc`.
2. Show memory from `/proc/meminfo`. Show the kernel version (`uname -r`) and kernel command line (`/proc/cmdline`).
3. 📘 List PCI devices (with kernel driver in use) and USB devices.
4. 📘 List block devices with `lsblk` and `lsblk -f`.
5. Explore `/sys/class/net` and `/sys/block` – what's in them?
6. 📘 List loaded modules. Show info about the `dummy` module.
7. 📘 Load `dummy`, confirm with `lsmod`, then remove it.
8. Show modules that depend on another (`lsmod` "Used by" column) – try removing one that's in use. What happens?
9. Watch `udev` events (`udevadm monitor`) in one terminal while creating a loop device in another (`sudo losetup -f --show ~/labs/zero.img`). Detach it afterwards.
10. Show recent kernel messages with `dmesg`, human-readable timestamps.

<details><summary>Solution</summary>
<pre><code>lscpu; cat /proc/cpuinfo; nproc
cat /proc/meminfo; uname -r; cat /proc/cmdline
lspci -k; lsusb
lsblk; lsblk -f
ls /sys/class/net; ls /sys/block
lsmod; modinfo dummy
sudo modprobe dummy; lsmod | grep dummy; sudo modprobe -r dummy
sudo modprobe -r &lt;MODULE_IN_USE&gt;     # "Module is in use"
sudo udevadm monitor                 # terminal 1
sudo losetup -f --show ~/labs/zero.img; sudo losetup -d /dev/loop&lt;N&gt;   # terminal 2
sudo dmesg -T | tail -30</code></pre>
</details>

**Check yourself:** What's the difference between `/proc`, `/sys` and `/dev`? `insmod` vs `modprobe`? Where do you blacklist a module?

---

## Lab 12 – Boot, systemd and logs

**Goal:** manage services, targets, logs and GRUB.

1. 📘 Show the default target and the current runlevel.
2. List running services. List all service unit files and whether they're enabled.
3. Install `apache2`. Check its status, stop it, start it, disable it at boot, re-enable it. Confirm with `is-active` and `is-enabled`.
4. 📘 Show logs for `apache2` only; logs since boot; only errors (priority `err`); follow live (`-f`).
5. Show which services slowed the boot (`systemd-analyze blame` and `critical-chain`).
6. 📘 Look at `/etc/default/grub` and `/boot/grub/grub.cfg`. Which one do you edit?
7. ⚠ Set `GRUB_TIMEOUT_STYLE=menu` and `GRUB_TIMEOUT=5`, regenerate the config, reboot and watch the menu appear. Press `e` on an entry to see the kernel line (Esc to cancel).
8. 📘 Schedule a reboot in 10 minutes with a message to users, check `who`, then cancel it. Send a message to all users with `wall`.
9. ⚠ (VM only) Switch to `multi-user.target` with `isolate`, then back to `graphical.target` (desktop installs).

<details><summary>Solution</summary>
<pre><code>systemctl get-default; runlevel
systemctl list-units --type=service --state=running
systemctl list-unit-files --type=service
sudo apt install -y apache2
systemctl status apache2; sudo systemctl stop apache2; sudo systemctl start apache2
sudo systemctl disable apache2; sudo systemctl enable apache2
systemctl is-active apache2; systemctl is-enabled apache2
journalctl -u apache2; journalctl -b; journalctl -p err -b; journalctl -f
systemd-analyze; systemd-analyze blame; systemd-analyze critical-chain
less /etc/default/grub           # edit this one; grub.cfg is generated
sudo vim /etc/default/grub; sudo update-grub; sudo reboot
sudo shutdown -r +10 "Rebooting for lab practice"; who; sudo shutdown -c
wall "Lab maintenance in 5 minutes"
sudo systemctl isolate multi-user.target; sudo systemctl isolate graphical.target</code></pre>
</details>

**Check yourself:** Put the boot stages in order (firmware → bootloader → kernel → init). Map runlevels 0, 1, 3, 5, 6 to systemd targets.

---

## Lab 13 – Packages and shared libraries

**Goal:** manage packages with apt/dpkg and inspect shared libraries.

1. 📘 Search for `htop`, show its details, install it, then remove it. Remove vs purge – what's the difference?
2. 📘 Which package owns `/bin/ls`? List every file installed by `coreutils`.
3. 📘 List installed packages and count them. Show the status of `openssh-server`.
4. Show what `apache2` depends on, and what depends on it (`apt-cache depends` / `rdepends`).
5. Download a `.deb` without installing it (`apt download tree`), inspect it with `dpkg -c` and `dpkg -I`.
6. Clean up: `autoremove` and `clean`. Where are package sources configured?
7. 📘 Show the shared libraries used by `/bin/ls` and by `ssh`.
8. 📘 Show the library cache (`ldconfig -p`) and find `libc`. Look in `/etc/ld.so.conf` and `/etc/ld.so.conf.d/`.
9. What does `LD_LIBRARY_PATH` do and why is it risky to set it globally?

<details><summary>Solution</summary>
<pre><code>apt search htop; apt show htop; sudo apt install -y htop; sudo apt remove htop
# purge also deletes the config files
dpkg -S /bin/ls; dpkg -L coreutils
dpkg -l | less; dpkg -l | grep -c '^ii'; dpkg -s openssh-server
apt-cache depends apache2; apt-cache rdepends apache2
cd ~/labs; apt download tree; dpkg -c tree_*.deb; dpkg -I tree_*.deb
sudo apt autoremove; sudo apt clean
ls /etc/apt/sources.list /etc/apt/sources.list.d/
ldd /bin/ls; ldd $(which ssh)
ldconfig -p | grep libc; cat /etc/ld.so.conf; ls /etc/ld.so.conf.d/</code></pre>
</details>

**Check yourself:** `apt` vs `dpkg` – which resolves dependencies? What command rebuilds the library cache after adding a library path?

---

## Lab 14 – Partitions and filesystems (loop devices)

**Goal:** partition a disk with MBR and GPT and create each type of filesystem – safely, on files.

Setup – two 2 GB virtual disks:

```bash
cd ~/labs
truncate -s 2G disk1.img disk2.img
LOOP1=$(sudo losetup -fP --show disk1.img); echo $LOOP1
LOOP2=$(sudo losetup -fP --show disk2.img); echo $LOOP2
```

> ⚠ Always double-check you're using `$LOOP1` / `$LOOP2` and not `/dev/sda`. `lsblk` before every destructive command. If you open a new terminal, set the variables again (`losetup -a` shows which loop is which).

1. 📘 Use `fdisk` on `$LOOP1` to create an **MBR** table with three primary partitions: 500 MB, 500 MB and 400 MB, plus one more for the rest. Print the table.
2. 📘 Use `gdisk` on `$LOOP2` to create a **GPT** table with two partitions: 1 GB (type `8300`, Linux) and the rest (type `8200`, swap).
3. Print both tables with `parted print` and with `lsblk`.
4. 📘 Make: **ext4** on `${LOOP1}p1`, **XFS** on `${LOOP1}p2`, **VFAT** on `${LOOP1}p3`, **Btrfs** on `${LOOP1}p4`, **ext4** with label `data` on `${LOOP2}p1`.
5. 📘 Make swap on `${LOOP2}p2`, turn it on, check `swapon --show` and `free -h`, then turn it off.
6. Show filesystem types, labels and UUIDs with `lsblk -f` and `blkid`.
7. Try making XFS on a 200 MB partition – what error do you get?
8. Change the label of the ext4 partition to `lab1` with `e2label`.

<details><summary>Solution</summary>
<pre><code>sudo fdisk $LOOP1
  o            (new MBR table)
  n p 1 &lt;Enter&gt; +500M
  n p 2 &lt;Enter&gt; +500M
  n p 3 &lt;Enter&gt; +400M
  n p 4 &lt;Enter&gt; &lt;Enter&gt;   (rest)
  t 3 b        (W95 FAT32 type – optional)
  p  w</code></pre>
<pre><code>sudo gdisk $LOOP2
  o y
  n 1 &lt;Enter&gt; +1G 8300
  n 2 &lt;Enter&gt; &lt;Enter&gt; 8200
  p  w y</code></pre>
<pre><code>sudo parted $LOOP1 print; sudo parted $LOOP2 print; lsblk $LOOP1 $LOOP2
sudo mkfs.ext4 ${LOOP1}p1
sudo mkfs.xfs ${LOOP1}p2
sudo mkfs.vfat ${LOOP1}p3
sudo mkfs.btrfs ${LOOP1}p4
sudo mkfs.ext4 -L data ${LOOP2}p1
sudo mkswap ${LOOP2}p2; sudo swapon ${LOOP2}p2; swapon --show; free -h; sudo swapoff ${LOOP2}p2
lsblk -f $LOOP1 $LOOP2; sudo blkid
sudo e2label ${LOOP1}p1 lab1</code></pre>
<p>XFS needs at least 300 MB on current versions – <code>mkfs.xfs</code> refuses smaller.</p>
</details>

**Check yourself:** MBR vs GPT – max partitions and max disk size? What is an extended partition? Why does ext4 have a journal?

---

## Lab 15 – Mounting and fstab

**Goal:** mount, unmount and make mounts permanent – without breaking the boot.

1. 📘 Create `/mnt/lab1`, `/mnt/lab2`, `/mnt/fat` and mount the ext4, XFS and VFAT partitions from Lab 14. Show them with `df -hT` and `findmnt`.
2. Copy some files onto `/mnt/lab1`. `cd` into it and try to unmount it. What's the error? Find who's using it with `fuser -vm` and `lsof`.
3. 📘 Remount `/mnt/lab1` **read-only**, try to write, then remount read-write.
4. Mount the VFAT partition with `uid=$(id -u)` so you own the files. Why doesn't `chmod` work on VFAT?
5. 📘 Add the `data` partition (`${LOOP2}p1`) to `/etc/fstab` using its **UUID**, mounted on `/mnt/data` with `defaults,nofail 0 2`.
6. 📘 Test fstab **before rebooting**: `mount -a` and `findmnt --verify`.
7. Introduce a deliberate typo in your fstab line (e.g. `ext5`) and run `findmnt --verify` – read the error. Fix it.
8. ⚠ Reboot. Loop devices aren't recreated at boot – does the machine still boot? Why? (Then remove the line, or re-run `losetup` and `mount -a`.)

<details><summary>Solution</summary>
<pre><code>sudo mkdir -p /mnt/{lab1,lab2,fat,data}
sudo mount ${LOOP1}p1 /mnt/lab1; sudo mount ${LOOP1}p2 /mnt/lab2; sudo mount ${LOOP1}p3 /mnt/fat
df -hT; findmnt
sudo cp /etc/*.conf /mnt/lab1/; cd /mnt/lab1; sudo umount /mnt/lab1   # target is busy
sudo fuser -vm /mnt/lab1; sudo lsof +f -- /mnt/lab1; cd ~
sudo mount -o remount,ro /mnt/lab1; sudo touch /mnt/lab1/x   # Read-only file system
sudo mount -o remount,rw /mnt/lab1
sudo umount /mnt/fat; sudo mount -o uid=$(id -u),gid=$(id -g) ${LOOP1}p3 /mnt/fat
# VFAT has no Unix permission fields – ownership/mode come from mount options
sudo blkid ${LOOP2}p1
echo 'UUID=&lt;UUID&gt;  /mnt/data  ext4  defaults,nofail  0  2' | sudo tee -a /etc/fstab
sudo mount -a; sudo findmnt --verify; df -hT /mnt/data</code></pre>
<p>It boots because of <code>nofail</code> – without it, systemd would wait for the missing device and drop to emergency mode.</p>
</details>

**Check yourself:** Name the six fstab fields. What does the last field (pass) control? Why UUIDs rather than `/dev/sdb1`?

---

## Lab 16 – Filesystem maintenance and repair

**Goal:** tune, check and repair filesystems – including recovering from a destroyed superblock.

1. 📘 Show the ext4 superblock details for `${LOOP1}p1` with `tune2fs -l` and `dumpe2fs -h`. Find the mount count, max mount count and reserved block count.
2. 📘 Set it to be checked every 20 mounts **or** every 2 weeks. Set the current mount count to 19, then unmount and mount – what happens?
3. Set the root reserve to 1 %. Turn on `errors=remount-ro` behaviour with `tune2fs -e`.
4. 📘 Unmount, then run a read-only check (`e2fsck -n`), then a forced full check (`e2fsck -f`).
5. Use `debugfs` (read-only) to list the root directory and show the inode of a file.
6. 📘 **Break it:** unmount, then zero the primary superblock:

   ```bash
   sudo dd if=/dev/zero of=${LOOP1}p1 bs=1024 seek=1 count=1
   ```

   Try to mount it. Find the backup superblock locations (`mke2fs -n` – **`-n` is essential**, it's a dry run). Repair with `e2fsck -b <BACKUP>`. Mount and check your files are back.
7. XFS: show info with `xfs_info` (mounted), then unmount and dry-run check with `xfs_repair -n`.
8. Btrfs: mount `${LOOP1}p4`, copy files on, run a `scrub` and show its status.
9. 📘 **Inode exhaustion:** make a tiny ext4 filesystem with very few inodes (`mkfs.ext4 -N 64` on `${LOOP2}p1` – ⚠ this wipes the `data` fs). Mount it and create files in a loop until it fails. Compare `df -h` and `df -i`.
10. 📘 **df vs du:** on `/mnt/lab1` create a 200 MB file, hold it open with `sleep 1000 < bigfile &`, then delete it. Compare `df -h` and `du -sh`. Find the culprit with `lsof +L1`. Kill it and compare again.

<details><summary>Solution</summary>
<pre><code>sudo tune2fs -l ${LOOP1}p1 | grep -iE 'mount count|reserved block|check'
sudo dumpe2fs -h ${LOOP1}p1
sudo tune2fs -c 20 -i 2w ${LOOP1}p1; sudo tune2fs -C 19 ${LOOP1}p1
sudo umount /mnt/lab1; sudo mount ${LOOP1}p1 /mnt/lab1; sudo dmesg | tail
# the kernel warns the max mount count has been reached; fsck runs at boot via the fstab pass field
sudo tune2fs -m 1 ${LOOP1}p1; sudo tune2fs -e remount-ro ${LOOP1}p1
sudo umount /mnt/lab1; sudo e2fsck -n ${LOOP1}p1; sudo e2fsck -f ${LOOP1}p1
sudo debugfs -R 'ls -l /' ${LOOP1}p1; sudo debugfs -R 'stat /&lt;FILE&gt;' ${LOOP1}p1
sudo dd if=/dev/zero of=${LOOP1}p1 bs=1024 seek=1 count=1
sudo mount ${LOOP1}p1 /mnt/lab1        # wrong fs type / bad superblock
sudo mke2fs -n ${LOOP1}p1              # DRY RUN – lists "Superblock backups stored on blocks: …"
sudo e2fsck -b &lt;BACKUP&gt; ${LOOP1}p1     # answer y, or add -y
sudo mount ${LOOP1}p1 /mnt/lab1; ls /mnt/lab1
xfs_info /mnt/lab2; sudo umount /mnt/lab2; sudo xfs_repair -n ${LOOP1}p2
sudo mkdir -p /mnt/btr; sudo mount ${LOOP1}p4 /mnt/btr; sudo cp -r /etc /mnt/btr/
sudo btrfs scrub start -B /mnt/btr; sudo btrfs scrub status /mnt/btr
sudo umount /mnt/data; sudo mkfs.ext4 -F -N 64 ${LOOP2}p1; sudo mount ${LOOP2}p1 /mnt/data
for i in $(seq 1 500); do sudo touch /mnt/data/f$i || break; done   # No space left on device
df -h /mnt/data; df -i /mnt/data       # space free, inodes 100 %
sudo dd if=/dev/zero of=/mnt/lab1/bigfile bs=1M count=200
sleep 1000 &lt; /mnt/lab1/bigfile &amp; sudo rm /mnt/lab1/bigfile
df -h /mnt/lab1; sudo du -sh /mnt/lab1     # df still counts it; du doesn't
sudo lsof +L1; kill %1; df -h /mnt/lab1</code></pre>
</details>

**Check yourself:** Why must you unmount before `e2fsck`? Why does ext4 keep backup superblocks? What is `lost+found` for?

---

## Lab 17 – LVM

**Goal:** build, grow and snapshot logical volumes.

Setup – two more virtual disks:

```bash
cd ~/labs; truncate -s 1G pv1.img pv2.img
PV1=$(sudo losetup -f --show pv1.img); PV2=$(sudo losetup -f --show pv2.img)
```

1. 📘 Make both loop devices **physical volumes**. Show them with `pvs` and `pvdisplay`.
2. 📘 Create a **volume group** `labvg` from the first PV only.
3. 📘 Create a 500 MB **logical volume** `lvdata`, put ext4 on it and mount it on `/mnt/lvm`. Copy files on.
4. Grow `lvdata` by 300 MB **and** the filesystem in one command. Confirm with `df -h`.
5. Try to grow it by another 500 MB – why does it fail? Add the second PV to the VG (`vgextend`) and try again.
6. Take a 100 MB **snapshot** of `lvdata`. Delete a file from `/mnt/lvm`. Mount the snapshot read-only and recover the file.
7. Show everything: `pvs`, `vgs`, `lvs`, `lsblk`.

<details><summary>Solution</summary>
<pre><code>sudo pvcreate $PV1 $PV2; sudo pvs; sudo pvdisplay
sudo vgcreate labvg $PV1; sudo vgs
sudo lvcreate -L 500M -n lvdata labvg
sudo mkfs.ext4 /dev/labvg/lvdata; sudo mkdir -p /mnt/lvm; sudo mount /dev/labvg/lvdata /mnt/lvm
sudo cp /etc/*.conf /mnt/lvm/
sudo lvextend -r -L +300M /dev/labvg/lvdata; df -h /mnt/lvm
sudo lvextend -r -L +500M /dev/labvg/lvdata   # Insufficient free space
sudo vgextend labvg $PV2; sudo lvextend -r -L +500M /dev/labvg/lvdata
sudo lvcreate -s -L 100M -n lvsnap /dev/labvg/lvdata
ls /mnt/lvm; sudo rm /mnt/lvm/&lt;FILE&gt;
sudo mkdir -p /mnt/snap; sudo mount -o ro /dev/labvg/lvsnap /mnt/snap; ls /mnt/snap
sudo cp /mnt/snap/&lt;FILE&gt; /mnt/lvm/
sudo pvs; sudo vgs; sudo lvs; lsblk</code></pre>
</details>

**Check yourself:** Put PV, VG, LV and filesystem in order. What happens to a snapshot when it fills up? Can you shrink XFS?

---

## Lab 18 – Quotas

**Goal:** limit how much space a user can use.

1. 📘 Remount `/mnt/lab1` with `usrquota,grpquota`.
2. 📘 Create the quota files (`quotacheck -cugm`) and turn quotas on.
3. 📘 Give `alice` a **soft** limit of 20 MB and a **hard** limit of 30 MB (`edquota` or `setquota`). Set the grace period to 1 day.
4. Make a directory on `/mnt/lab1` owned by alice. As alice, write 25 MB, then 40 MB. What happens at each step?
5. 📘 Report usage with `repquota -a` and `quota -u alice`.
6. Turn quotas off.

<details><summary>Solution</summary>
<pre><code>sudo mount -o remount,usrquota,grpquota /mnt/lab1
sudo quotacheck -cugm /mnt/lab1; sudo quotaon -v /mnt/lab1
sudo setquota -u alice 20M 30M 0 0 /mnt/lab1     # or: sudo edquota -u alice
sudo edquota -t
sudo mkdir /mnt/lab1/alice; sudo chown alice /mnt/lab1/alice
sudo -u alice dd if=/dev/zero of=/mnt/lab1/alice/f1 bs=1M count=25   # warning: soft limit exceeded
sudo -u alice dd if=/dev/zero of=/mnt/lab1/alice/f2 bs=1M count=40   # Disk quota exceeded at the hard limit
sudo repquota -a; sudo quota -u alice
sudo quotaoff -v /mnt/lab1</code></pre>
<p>⚠ On cloud/minimal kernels, <code>quotaon</code> may say *"Quota format not supported in kernel"* – install <code>linux-modules-extra-$(uname -r)</code> and try again.</p>
</details>

**Check yourself:** Soft vs hard limit? What happens when the grace period runs out? Block vs inode quotas?

---

## Lab 19 – Observability and performance

**Goal:** read the system's vital signs and find the bottleneck. Use the *Observability and Troubleshooting Tool Reference* to interpret the output.

1. Run `vmstat 1 5` on an idle system and note `us sy id wa st`.
2. In a second terminal start `stress-ng --cpu 2 --timeout 120s`. Re-run `vmstat 1 5` and `mpstat -P ALL 1 3`. Which columns changed?
3. Start `stress-ng --io 2 --hdd 1 --timeout 120s`. Watch `iostat -xz 1 5` – look at `%util`, `r_await`/`w_await` and `aqu-sz`. Then check `vmstat` `wa`.
4. Find the top CPU processes with `ps … --sort=-%cpu` and with `pidstat 1 5`. Why might `ps %CPU` differ from `top`?
5. Look at your shell's memory map with `pmap -x $$`. What is RSS?
6. Start `stress-ng --vm 1 --vm-bytes 512M --timeout 60s` and watch `free -h` and `vmstat` `si/so`.
7. Network counters: `nstat -n`, wait 10 seconds while you `curl` a few sites, then `nstat` – look for retransmits.
8. (perf) Check `/proc/sys/kernel/perf_event_paranoid`. Run `sudo perf top` while `stress-ng --cpu 1` runs. Run `sudo perf stat -- ls -R /usr > /dev/null`.

<details><summary>Solution</summary>
<pre><code>vmstat 1 5
stress-ng --cpu 2 --timeout 120s &amp;      # us goes up, id goes down
vmstat 1 5; mpstat -P ALL 1 3
stress-ng --io 2 --hdd 1 --timeout 120s &amp;
iostat -xz 1 5; vmstat 1 5              # wa rises, disk %util high
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head; pidstat 1 5
# ps %CPU = average over the process's whole lifetime; top = the last interval
pmap -x $$       # RSS = resident set size: the memory actually in RAM
stress-ng --vm 1 --vm-bytes 512M --timeout 60s &amp; watch -n1 free -h
nstat -n; sleep 10; nstat | grep -iE 'retrans|drop'
cat /proc/sys/kernel/perf_event_paranoid
stress-ng --cpu 1 --timeout 60s &amp; sudo perf top
sudo perf stat -- ls -R /usr &gt; /dev/null</code></pre>
<p>In VMware VMs, hardware counters (cycles, instructions) often show <code>&lt;not supported&gt;</code> – that's the hypervisor, not you.</p>
</details>

**Check yourself:** What does a high `st` tell you on a cloud VM? High `wa` with low `us`? Load average vs CPU utilisation?

---

## Lab 20 – Preventive maintenance

**Goal:** practise the routine checks from the *Preventive Maintenance Cheat Sheet*.

1. Try `smartctl -H` and `-a` on your real disk. (On a VM/EBS it'll probably say SMART isn't supported – why?)
2. Run `fstrim -av` and check the `fstrim.timer` is enabled.
3. Dry-run logrotate and read one config in `/etc/logrotate.d/`.
4. Show journal disk usage and vacuum it to 200 MB.
5. Find the 10 biggest directories under `/var`.
6. List all systemd timers – which maintenance jobs already run automatically?
7. Check `/etc/fstab` with `findmnt --verify` and confirm `/` has `errors=remount-ro`.
8. Write a tiny script `~/labs/healthcheck.sh` that prints `df -h`, `df -i`, `free -h`, `uptime` and the last 5 error-level journal lines. Make it executable and run it.

<details><summary>Solution</summary>
<pre><code>sudo smartctl -H /dev/sda; sudo smartctl -a /dev/sda   # virtual disks don't pass SMART through
sudo fstrim -av; systemctl status fstrim.timer
sudo logrotate -d /etc/logrotate.conf; cat /etc/logrotate.d/rsyslog
journalctl --disk-usage; sudo journalctl --vacuum-size=200M
sudo du -xh /var --max-depth=2 2&gt;/dev/null | sort -h | tail -10
systemctl list-timers --all
sudo findmnt --verify; grep -w / /etc/fstab
cat &gt; ~/labs/healthcheck.sh &lt;&lt; 'EOF'
#!/bin/bash
echo "== Disk =="; df -h -x tmpfs -x squashfs
echo "== Inodes =="; df -i -x tmpfs -x squashfs
echo "== Memory =="; free -h
echo "== Load =="; uptime
echo "== Recent errors =="; journalctl -p err -n 5 --no-pager
EOF
chmod +x ~/labs/healthcheck.sh; ~/labs/healthcheck.sh</code></pre>
</details>

---

## Lab 21 – Capstone challenges

No step-by-step this time – just the brief. Use any notes you like.

### Challenge A – New data disk for a team

A new 3 GB disk has arrived for the `devs` team.

- Create it as a loop device. Partition it with **GPT**, one partition.
- Put it under **LVM** (`teamvg` / `teamlv`, 2 GB), format **ext4**, label `team`.
- Mount it permanently on `/srv/team` using its **UUID** and `nofail`. Prove fstab is valid without rebooting.
- Directory owned by `root:devs`, group members can create files, files inherit the group, nobody can delete anyone else's files.
- `alice` and `bob` each get a 200 MB soft / 250 MB hard quota.
- Take a backup of `/srv/team` as a dated `.tar.gz` and an LVM snapshot.
- Grow `teamlv` to 2.5 GB with no downtime.

### Challenge B – Break and fix

Get a friend (or a second terminal and a coin toss) to do one of these, then diagnose and fix it **without** reading what was done:

1. Zero the superblock of a test ext4 filesystem.
2. Fill a filesystem to 100 % with a deleted-but-open file.
3. Exhaust a filesystem's inodes.
4. Add a bad line to `/etc/fstab` (⚠ test with `findmnt --verify`, don't reboot – or do, on a snapshot VM, and recover from emergency mode).
5. `chmod 000` a script and make it un-runnable; strip the execute bit from a directory.
6. Run a runaway `stress-ng` at nice 0 and find + tame it using only `top`.
7. Stop and disable `apache2` and `ssh`… then work out why a "website is down" using `systemctl` and `journalctl`.

### Challenge C – One-liners

Write a single command line for each:

1. The 5 biggest files under `/var/log`.
2. The number of unique shells used in `/etc/passwd`.
3. Every user with a UID ≥ 1000, sorted alphabetically.
4. Archive every `.conf` file in `/etc` changed in the last 7 days.
5. Kill every process owned by `bob`.
6. Show the 3 processes using the most memory, with their RSS in MB.

<details><summary>Possible answers to Challenge C</summary>
<pre><code>sudo find /var/log -type f -printf '%s %p\n' | sort -rn | head -5
cut -d: -f7 /etc/passwd | sort -u | wc -l
awk -F: '$3 &gt;= 1000 {print $1}' /etc/passwd | sort
sudo find /etc -name '*.conf' -mtime -7 -print0 | sudo tar -czvf recent-conf.tar.gz --null -T -
sudo pkill -u bob
ps -eo pid,comm,rss --sort=-rss | head -4 | awk 'NR==1 {print; next} {printf "%s %s %.1f MB\n", $1, $2, $3/1024}'</code></pre>
</details>

---

## Cleanup

Run this when you've finished (or before redoing the disk labs from scratch):

```bash
sudo umount /mnt/{lab1,lab2,fat,data,btr,lvm,snap} 2>/dev/null
sudo swapoff -a; sudo swapon -a                       # re-enable only the swap in fstab
sudo lvremove -y labvg 2>/dev/null; sudo vgremove -y labvg 2>/dev/null
sudo pvremove $PV1 $PV2 2>/dev/null
sudo losetup -a | grep labs                           # check which loops are ours
sudo losetup -d <LOOP_DEVICES>
sudo sed -i.bak '\#/mnt/data#d' /etc/fstab            # remove the lab fstab line (backup kept)
sudo findmnt --verify
sudo userdel -r alice; sudo userdel -r bob; sudo groupdel devs
sudo rm -rf /srv/shared ~/labs/*.img
```

> Or simply roll back to the VM snapshot you took in Lab 0.
