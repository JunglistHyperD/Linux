# LPIC-1 101 – Command Line Basics – Cheat Sheet

Shells, variables, help, text processing, file management, archives, data streams, process control, regex/grep and vi from course 4. Nothing here changes in the cloud – it's identical on an EC2 instance.

> ➕ = not in the course, added for real-world use. ⚠ = correction to what the course says.

---

## 1. Shells

- The command line is a **command language interpreter** – it translates your commands into something the OS can execute.
- Every command line is a **shell**: a self-contained environment with its own rules and variables.
- **bash** = the shell used throughout the course. ⚠ It stands for **Bourne Again SHell** – `sh` is the original **Bourne shell**.
- Commands work the same typed at the prompt or saved in a **script** (an executable text file of commands) – scripting is where these tools really pay off.

```bash
sh          # start a new sh shell inside the current one (plainer prompt)
exit        # leave it → back to bash; exit again closes the terminal
```

```bash
echo $0     # ➕ which shell am I in?
```

---

## 2. Variables

- `$` tells bash "this is a variable name", not literal text.
- Bash is **case-sensitive**: `$USER` and `$user` are **different** variables.

```bash
echo Hello world        # print text
echo $USER              # print a variable – USER = current username (set by the system)
```

```bash
user=myname             # create a variable: name=value (NO spaces around =)
echo $user              # → myname
```

⚠ The course sets `user=myname` then echoes `$USER` – that prints your login name, not `myname`. Lowercase `user` is a separate variable.

```bash
unset user              # delete the variable
```

```bash
pwd                     # print working directory (the PWD variable tracks it as you cd)
uname -a                # kernel version, architecture, hostname, date
```

⚠ `uname` is a **command**, not a variable.

### Shell variables vs environment variables

| Command | Shows | Notes |
|---|---|---|
| `set` | **All** shell variables **+ functions** | Includes variables not yet exported |
| `env` | **Environment** variables only (exported) | No functions |
| `export NAME` | – | Puts a variable into the environment → **child processes inherit it** |
| `unset NAME` | – | Removes it (a trace may remain in `_` until the shell exits) |

**The child-shell demo:**

1. Create a plain shell variable:

```bash
stuff=hello
set | grep stuff        # ✅ found
env | grep stuff        # ❌ nothing – not exported yet
```

2. Open a child shell – it doesn't see it:

```bash
bash
echo $stuff             # (empty)
exit
```

3. Export it, then try again:

```bash
export stuff
env | grep stuff        # ✅ now in the environment
bash
echo $stuff             # ✅ hello – inherited by the child shell
exit
```

➕ Set and export in one go, and make it permanent:

```bash
export stuff=hello                     # define + export
echo 'export stuff=hello' >> ~/.bashrc # survive new shells / reboots
```

---

## 3. Getting help – man, apropos, history

### man

```bash
man ls                  # manual page for a command
man bash                # huge – covers shell built-ins like unset, export
```

Man pages are laid out as: **NAME · SYNOPSIS · DESCRIPTION · AUTHOR · BUGS · COPYRIGHT · SEE ALSO**.

The number in the header, e.g. `LS(1)`, is the **section** – the exam expects these:

| Section | Contains |
|---|---|
| **1** | User commands |
| **2** | System calls (kernel functions) |
| **3** | Library calls (C library functions) |
| **4** | Special files / devices (`/dev`) |
| **5** | File formats + config files (e.g. `/etc/passwd`) |
| **6** | Games |
| **7** | Miscellaneous (conventions, overviews) |
| **8** | System administration commands (usually root) |
| **9** | Kernel routines |

```bash
man 5 passwd            # ➕ pick a section: the passwd FILE format, not the passwd command
```

Keys inside man (same as `less`):

| Key | Does |
|---|---|
| `/text` | Search forward (`n` / `N` = next / previous match) |
| `Space` / `b` | Page down / up |
| `q` | Quit |

### apropos – find a command when you don't know its name

```bash
apropos partition       # search man page names + descriptions
```

```bash
man -k partition        # ➕ same thing
whatis ls               # ➕ one-line description of a command
```

### history

```bash
history                 # previous commands, numbered
history | grep ssh      # search it
```

⚠ The list is **oldest first** (most recent at the bottom), not reversed.

```bash
cat ~/.bash_history     # the hidden file it's saved in (editable) – written when the shell exits
```

➕ Re-running commands:

| Shortcut | Does |
|---|---|
| `!!` | Repeat the last command (`sudo !!` = last command with sudo) |
| `!42` | Run history entry 42 |
| `Ctrl-R` | Search history as you type |

---

## 4. Text processing tools

"Nearly everything in Linux is a text file" – config in `/etc`, scripts, logs – so filtering text is a core admin skill. Most tools **only print** – the original file is untouched.

- **Pipe** `|` (Shift + `\`) = send one command's output into the next: `cat file | tr a-z A-Z`
- **Redirect** `>` = save output to a file: `cut -d: -f1 /etc/passwd > users.txt` (full detail in section 7)

### ➕ Practice files (create these to follow along)

```bash
printf 'one\ttwo\tthree\nfour five six\n' > file
printf '1 cat\n2 dog\n3 fish\n' > part1
printf '1 red\n2 blue\n3 green\n' > part2
printf 'apple\napple\npear\nplum\nplum\nfig\n' > dupes
```

### Viewing

| Command | Does |
|---|---|
| `cat file` | Print a file (cat = con**cat**enate – it can join files: `cat a b > c`) |
| `cat -n file` | …with line numbers |
| `cat -A file` | …showing hidden characters: tabs as `^I`, line ends as `$` |
| `less file` | Page through a big file (arrows, PgUp/PgDn, `/` search, `q` quit). `more` = older, simpler version |
| `head -n 5 file` | First 5 lines (default 10) |
| `tail -n 3 /etc/group` | Last 3 lines (default 10) |
| `tail -f /var/log/syslog` | **Follow** – keep printing new lines as they're written. Watch events live; Ctrl-C to stop |
| `nl file` | Print with line numbers (like `cat -n`) |
| `wc file` | Count **lines, words, bytes** (`-l` lines only) |
| `od file` | **Octal dump** – raw characters in other formats |
| `od -a file` | Named characters: `ht` = tab, `sp` = space, `nl` = newline |
| `od -c file` | C-style escapes: `\t` = tab, `\n` = newline (⚠ course says `/t`, `/m`) |

### Formatting

| Command | Does |
|---|---|
| `expand -t 15 file` | Tabs → spaces (tab stops every 15 columns) |
| `unexpand -a -t 2 file` | Spaces → tabs (`-a` = all blanks, not just leading ones) |
| `fmt -w 40 file` | Re-wrap paragraphs to max 40 characters wide |
| `fmt -t file` | Indent paragraph lines after the first differently |
| `pr -d file` | Paginate for printing, **double-spaced** |
| `pr -l 20 file` | Page **length** of 20 lines |

### Columns and fields

```bash
cut -d: -f1 /etc/passwd          # -d: = fields split on ':'   -f1 = print field 1 → usernames
```

```bash
cut -d: -f1,7 /etc/passwd        # ➕ fields 1 and 7 → user + login shell
```

```bash
paste part1 part2                # files side by side (tab-separated)
paste -s part1 part2             # each file on one line, one after the other (sequential)
```

```bash
join part1 part2                 # merge lines sharing a common first field → 1 cat red …
```

➕ `join` expects both files **sorted** on the join field.

### Sorting and duplicates

| Command | Does |
|---|---|
| `sort file` | Alphabetical |
| `sort -r file` | Reverse alphabetical |
| `sort -n file` | Numeric, ascending (so 10 comes after 9, not after 1) |
| `sort -nr file` | Numeric, descending |
| `uniq file` | Collapse duplicate lines |
| `uniq -u file` | Only lines that are **never** repeated |
| ➕ `uniq -d file` | Only the lines that **are** repeated |
| ➕ `uniq -c file` | Prefix each line with its count |

⚠ `uniq` only spots **adjacent** duplicates – sort first:

```bash
sort dupes | uniq -c | sort -nr   # ➕ classic "top N" pattern: count occurrences, most common first
```

### Transforming

`tr` – translate characters (reads stdin, so pipe into it):

```bash
cat file | tr a-z A-Z            # lowercase → uppercase
```

```bash
tr -d '\r' < win.txt > unix.txt  # ➕ delete characters – strip Windows line endings
```

`sed` – **s**tream **ed**itor (could fill a whole course; this is the exam minimum):

```bash
sed 's/dog/horse/' part1         # substitute first "dog" on each line with "horse"
```

```bash
sed '/dog/d' part1               # delete every line containing "dog"
```

➕ Next steps:

```bash
sed 's/dog/horse/g' part1        # g = every match on the line, not just the first
sed -i 's/dog/horse/g' part1     # -i = edit the file IN PLACE (permanent!)
sed -n '2,3p' part1              # print only lines 2–3
```

### Splitting

`split` is one of the few tools that **creates files** by default:

```bash
split -l 2 dupes                 # chunks of 2 lines → xaa, xab, xac …
ls x*
```

- Default chunk = **1,000 lines**. The course's `split -2` is the old shorthand for `-l 2`.
- ➕ `split -b 100M big.iso part_` = split by size, with your own prefix. Rejoin with `cat part_* > big.iso`.

---

## 5. File and directory management

Basic survival skills – on a headless server, remote machine or container there's no GUI file manager.

| Command | Does |
|---|---|
| `ls` | List the current directory |
| `ls -l` | Long listing: permissions, owner, size, date |
| `touch file1` | Create an empty file – or, if it exists, update its timestamp |
| `mkdir newdir` | Create a directory (absolute path to create it elsewhere; `sudo` if you need admin rights) |
| `mkdir -p a/b/c` | Create a whole tree, including any missing **parent** directories |
| `cp file1 newplace/` | Copy a file into a directory |
| `cp -r dir1 newplace/` | Copy a directory **recursively** (all files + subdirectories) |
| `mv file1 file2` | **Rename** (same directory) … |
| `mv file1 newplace/` | … or **move** a file or directory tree |
| `file file1` | Identify what a file actually is (text, binary, directory …) |
| `rm file1` | Delete a file |
| `rm -r dir1` | Delete a directory and **everything** in it |
| `rm -i file1` | Ask before each deletion |
| `rmdir dir1` | Delete an **empty** directory (⚠ the course says `rm -dir` – it's `rmdir`, or `rm -d`) |

⚠ `rm` **doesn't ask** and there's **no trash can** – once run, the files are gone. Use `rm -i` while learning (or the `rm='rm -i'` alias).

### Globbing – wildcards in file names

The shell expands these **before** the command runs:

| Pattern | Matches | Example (files `file1`, `file2`, `file22`) |
|---|---|---|
| `?` | Exactly **one** character | `rm file?` → `file1`, `file2` (not `file22`) |
| `*` | **Any number** of characters (incl. none) | `rm file*` → all three |
| ➕ `[12]` | One character from the set | `ls file[12]` → `file1`, `file2` |
| ➕ `[0-9]` | One character from a range | `ls file[0-9][0-9]` → `file22` |

```bash
ls | grep ^fi           # course demo: names starting with "fi" (grep regex, not a glob)
```

```bash
echo rm file*           # ➕ dry run – shows exactly what the glob expands to before you delete
```

---

## 6. Archives, compression and disk copies

**Archive** = many files bundled into **one** file. **Compression** = making it smaller. `tar` does both (it calls gzip/bzip2/xz for the compression).

### tar (Tape ARchive)

| Command | Does |
|---|---|
| `tar -cvf newarch.tar *` | **c**reate, **v**erbose, archive **f**ile `newarch.tar` from all files in the current directory |
| `tar -czvf newarch.tar.gz *` | …and compress it with **gzip** (`z`) |
| `tar -rvf newarch.tar extra.txt` | **Append** files to an existing (uncompressed) archive |
| `tar -xvf newarch.tar` | E**x**tract into the current directory |
| ➕ `tar -xzvf newarch.tar.gz -C /tmp/restore` | Extract a gzipped archive into another directory |
| ➕ `tar -tvf newarch.tar` | List the contents without extracting |

⚠ **The archive name must come straight after `f`**, then the files to include – `tar -cvf ARCHIVE FILES`. The exam expects you to know this. That's why `z` goes *before* `f` in `-czvf`.

⚠ The course says uppercase `A` appends. `-A` (`--concatenate`) appends **another tar archive**; to add ordinary files use **`-r`**. Neither works on a compressed archive.

| Extension | Means | ➕ tar flag |
|---|---|---|
| `.tar` | Plain archive, not compressed | – |
| `.tar.gz` / `.tgz` | tar + **gzip** | `z` |
| `.tar.bz2` | tar + **bzip2** | `j` |
| `.tar.xz` | tar + **xz** | `J` |

### Standalone compression tools

```bash
gzip file1              # → file1.gz (replaces the original)
gunzip file1.gz         # back to file1
```

```bash
bzip2 file1             # → file1.bz2   (bunzip2 to undo)
xz file1                # → file1.xz    (unxz to undo)
```

➕ Rough guide: **gzip** = fastest, **bzip2** = smaller, **xz** = smallest but slowest. Add `-k` to keep the original file.

### cpio – archives from a piped list of files

`cpio` reads the **list of file names from stdin**, so it pairs naturally with `ls` or `find`.

Create an archive (`-o` = copy-**o**ut) from the files listed:

```bash
ls | cpio -o > lsarch.cpio
```

…compressed:

```bash
ls | cpio -o | gzip > lsarch.cpio.gz
```

Archive only `.txt` files up to 4 directory levels below `/`:

```bash
find / -maxdepth 4 -name "*.txt" | cpio -o > txtarch.cpio
```

➕ Extract (`-i` = copy-**i**n, `-d` = create directories as needed):

```bash
cpio -id < txtarch.cpio
```

(Same `cpio -id` you used with `rpm2cpio` in course 3.)

### dd – exact byte-for-byte copies

`dd if=SOURCE of=DESTINATION` – **i**nput **f**ile and **o**utput **f**ile. Copies a partition or whole drive in its **exact original format** – a cloned boot drive boots like the original.

Back up one partition to an image file:

```bash
sudo dd if=/dev/sdb1 of=/mnt/drive/sdb1.img
```

Clone a whole drive:

```bash
sudo dd if=/dev/sdb of=/mnt/drive/sdb.img
```

➕ Faster, with a progress bar:

```bash
sudo dd if=/dev/sdb of=/mnt/drive/sdb.img bs=4M status=progress
```

⚠ Nicknamed **"disk destroyer"**: swap `if` and `of` and you overwrite the source. **Check device names with `lsblk` first.**

➕ `scp` and `rsync` do the same kinds of copy **between machines** (covered later).

---

## 7. Data streams and redirection

Every program has three standard streams (file descriptors):

| Number | Name | Default |
|---|---|---|
| **0** | **stdin** – standard input | Keyboard |
| **1** | **stdout** – standard output | Screen |
| **2** | **stderr** – standard error | Screen |

| Syntax | Does |
|---|---|
| `cmd > file` | stdout → file, **overwrite** (same as `1>`) |
| `cmd >> file` | stdout → file, **append** |
| `cmd 2> file` | stderr → file (errors only) |
| `cmd1 \| cmd2` | stdout of cmd1 → stdin of cmd2 |
| `cmd \| tee file` | Show on screen **and** write to file |
| ➕ `cmd 2>> file` | Append errors |
| ➕ `cmd > file 2>&1` | stdout **and** stderr → same file (`&>` file in bash) |
| ➕ `cmd 2> /dev/null` | Discard errors |
| ➕ `cmd < file` | file → stdin |

Course examples:

```bash
cat /var/log/syslog | grep eth0         # pipe: only lines mentioning eth0
```

```bash
tail /var/log/syslog 1> logdata         # stdout to a file (the 1 is optional)
tail /var/log/syslog >> logdata         # append instead of overwrite
```

```bash
cat file1 2> errors                     # file1 exists → errors stays empty
cat nosuchfile 2> errors                # error message lands in errors
cat errors
```

```bash
ls -l | tee list.txt                    # see the listing AND save it
```

```bash
ls -l | tee -a list.txt                 # ➕ tee -a = append
```

---

## 8. xargs – turn a list into arguments

`xargs` reads items from stdin and passes them as **arguments** to a command – the glue between list producers (`find`, `grep -l`, `pgrep`) and commands that don't read stdin (`rm`, `cp`, `chmod`, `kill`). Use it when you need a more complicated filter than the command itself allows.

Course example – which `.c` files on the system include `stdlib.h`?

```bash
sudo find / -name "*.c" | xargs grep -l "stdlib.h"
```

➕ More patterns:

Delete what `find` found – safe with spaces/quotes in names (**default pattern**):

```bash
find . -name "*.tmp" -print0 | xargs -0 rm -f
```

Search inside many files (`-l` = file names only):

```bash
find /etc -name "*.conf" -print0 | xargs -0 grep -l "PermitRootLogin"
```

Place each item mid-command with `-I {}` (one command per item):

```bash
ls *.log | xargs -I {} cp {} /backup/{}.bak
```

One argument per command with `-n`:

```bash
echo host1 host2 host3 | xargs -n 1 ping -c 1
```

Parallel – 4 jobs at once with `-P`:

```bash
find . -name "*.log" -print0 | xargs -0 -n 1 -P 4 gzip
```

Look before you leap – `-p` asks y/n, `-t` prints each command:

```bash
find . -name "*.bak" | xargs -p rm
```

Skip entirely if nothing matched with `-r` (otherwise GNU xargs runs the command once with no arguments):

```bash
grep -l "DEPRECATED" *.py | xargs -r sed -i 's/DEPRECATED/LEGACY/g'
```

Kill processes by name:

```bash
pgrep -f "python3 -m http.server" | xargs -r kill
```

Reshape lists (no command = `echo`):

```bash
cat hosts.txt | xargs              # many lines → one line
echo "a b c d e f" | xargs -n 2    # → rows of 2
```

Several commands per item via `sh -c`:

```bash
find . -name "*.sh" -print0 | xargs -0 -I {} sh -c 'chmod +x "{}" && echo "fixed {}"'
```

| Option | Does |
|---|---|
| `-0` | Items separated by null characters (pair with `find -print0`) |
| `-I {}` | Replace `{}` with each item |
| `-n N` | At most N arguments per command |
| `-L N` | N input lines per command |
| `-P N` | N commands in parallel |
| `-p` / `-t` | Prompt before / print each command |
| `-r` | Don't run if input is empty (GNU) |
| `-d '\n'` | Split on newlines only, keeping spaces within a line (GNU) |

⚠ Plain `xargs` splits on **any whitespace** – `my report.txt` becomes two arguments. Use `-print0 | xargs -0` or `-d '\n'` when names might contain spaces. `find -exec cmd {} +` batches like xargs; reach for xargs when you want `-P` or the list doesn't come from `find`.

---

## 9. Processes – finding, killing and controlling them

### What's running?

| Command | Shows |
|---|---|
| `ps` | Processes in **this shell** only |
| `ps aux` | **Every** process on the system: user, PID, %CPU, %MEM, command (right-hand column) |
| `ps aux \| grep sshd` | Narrow the hundreds of lines down |
| `pgrep -u root sshd` | Just the **PID(s)** of `sshd` processes started by `root` |
| `top` | Live list of the biggest CPU / memory users – `q` to quit |
| `free -h` | Memory used / free, human-readable |
| `uptime` | Time since boot (+ load averages) |

```bash
pgrep -a sshd           # ➕ PIDs plus the full command line
```

(Deeper detail on `ps`, `top` and their columns: see the Observability Tool Reference.)

### Killing a frozen process

Find its **PID** or **name** with `top` / `ps`, then:

| Command | Targets | Notes |
|---|---|---|
| `kill 1234` | One **PID** | Sends signal 15 (SIGTERM) by default |
| `kill -9 1234` | One PID | Force-kill |
| `killall myapp` | Every process with that **exact name** | |
| `pkill myapp` | Every process whose name **contains** the pattern | ⚠ see below |

**Signals** (`kill -<number>` or `kill -<NAME>`):

| # | Name | Means |
|---|---|---|
| **1** | **SIGHUP** | Hang up – the parent shell/terminal closed. Many daemons treat it as "reload your config" |
| **2** | **SIGINT** | Interrupt – the same as pressing **Ctrl-C** |
| **9** | **SIGKILL** | **Force** kill – the process can't catch or ignore it, so no clean-up |
| **15** | **SIGTERM** | Polite "please terminate" – the **default**. The process can tidy up first |

⚠ The course says SIGTERM "immediately terminates". It's the **polite** request; **SIGKILL (9)** is the immediate, unblockable one. Try 15 first, 9 only if that fails.

⚠ **pkill matches part of the name** – it doesn't "guess" misspellings. `pkill ssh` also matches `sshd` and would cut off your own SSH session. Check what it would hit first with `pgrep -a ssh`.

```bash
kill -l                 # ➕ list every signal name and number
```

⚠ **Zombie process** – the course describes a leftover GUI window. A real zombie is a process that has **finished** but whose **parent hasn't collected its exit status** yet. It shows as `Z` in `ps`, uses no CPU or memory, and disappears when the parent reaps it or exits (a reboot is rarely needed). Lots of zombies = a buggy parent program.

### Background jobs (job control)

| Action | Does |
|---|---|
| `cmd &` | Start in the **background** – prints `[job ID] PID`, prompt comes straight back |
| `jobs` | List this shell's jobs and their status |
| `fg %1` | Bring job 1 to the **foreground** |
| **Ctrl-Z** | **Suspend** (pause) the foreground job |
| `bg %1` | Resume job 1 in the **background** |
| `nohup cmd &` | Keep running even after you close the shell (output → `nohup.out`) |

The course demo – a long copy:

1. Start it in the background:

```bash
cp bigfile bigfile2 &          # → [1] 4321  (job 1, PID 4321)
```

2. Check on it:

```bash
jobs
```

3. Bring it forward, then push it back:

```bash
fg %1                          # now in the foreground – prompt is busy
```

Press **Ctrl-Z** to pause it, then:

```bash
bg %1                          # carries on in the background
```

4. A job that must survive logging out:

```bash
nohup cp bigfile bigfile3 &
```

- `fg 1` / `bg 1` also work; `%1` is the formal job-ID syntax (`kill %1` kills job 1).
- `ps` = this shell's processes · `ps aux` = the whole system.

### Priorities – nice and renice

When processes compete for the CPU, the scheduler uses each one's **nice value** to decide who goes first – "how nice is this process being to everyone else?"

```text
-20 ◄─────────────── 0 ───────────────► +19
highest priority   default        lowest priority
"not nice at all"                 "really nice – lets everyone else go first"
```

- Every process starts at **0**. **Higher nice = lower priority.**
- Only **root** can make a process *less* nice (lower the value / go negative). Normal users can only raise their own.
- ➕ Each step ≈ a 10% difference in CPU share against a competitor – and it **only matters under contention**: on an idle box a +19 process still gets all the CPU it wants.

**In `top`:**

| Where | Shows |
|---|---|
| **NI** column | The nice value |
| **PR** column | Kernel priority = **20 + NI** (NI 0 → PR 20 · NI 19 → PR 39 · NI -20 → PR 0). Lower PR runs sooner. ➕ `rt` = real-time, not affected by nice |
| ➕ `ni` in the `%Cpu(s)` line | % CPU spent on niced (positive NI) processes – background work soaking up spare CPU |
| ➕ `r` key | Renice a process from inside top |

**Start a process with a nice value – `nice`:**

```bash
sudo nice -10 apt-get install somepackage    # course syntax: -10 = nice value of +10
```

```bash
sudo nice --10 apt-get install somepackage   # two dashes = dash + minus sign → nice value -10
```

```bash
nice -n 10 tar -czf backup.tar.gz /home      # ➕ clearer modern form: -n VALUE (negative: -n -10)
```

⚠ **`nice` reads the first dash as an option dash**, so `nice -10` means **+10**, and you need `--10` for **-10**. `-n` avoids the confusion.

**Change a running process – `renice`:**

```bash
sudo renice -10 -p 1234      # set PID 1234 to -10 (here the dash IS the minus sign)
```

```bash
sudo renice 10 -u ubuntu     # every process of user ubuntu → +10
```

```bash
sudo renice 5 -g developers  # every process of group developers → +5
```

```bash
renice -n 15 -p 1234         # ➕ modern explicit form
```

⚠ **`renice` takes the number directly** – a single dash *is* a minus sign. The opposite of `nice`. (The course agrees: "Don't blame me – I didn't make these rules.")

**View nice values with ps:**

```bash
ps -elf                          # long listing with an NI column (and PRI)
ps -elf | grep sshd              # one program
```

```bash
ps -eo pid,ni,pri,comm --sort=-ni | head   # ➕ just the useful columns, nicest first
```

➕ Typical use: run backups, log compression and big batch jobs at `nice -n 19` so they never slow down users or production services. Nice only covers CPU – for disk-heavy jobs add **`ionice -c3`** (disk access only when idle):

```bash
nice -n 19 ionice -c3 rsync -a /data /backup
```

### screen – several terminals inside one

Install with `sudo apt-get install screen`. Every key combination starts with **Ctrl-a** (the docs write it as **`C-a`**): press Ctrl-a, release, then the key.

From the normal shell:

| Command | Does |
|---|---|
| `screen` | Start a new screen session |
| `screen -ls` | List running sessions |
| `screen -x` | Attach to a running session (➕ `screen -r` = reattach a detached one) |

Inside screen:

| Keys | Does |
|---|---|
| `Ctrl-a c` | **Create** a new window |
| `Ctrl-a w` | Show the **window** list in the bottom bar |
| `Ctrl-a d` | **Detach** – back to the normal shell; everything keeps running |
| `Ctrl-a S` | **Split** the display horizontally |
| `Ctrl-a Tab` | Jump between split regions |
| `Ctrl-a \` | Quit screen and **all** its programs (⚠ the course shows `Ctrl-a /` – it's a **backslash**) |
| ➕ `Ctrl-a n` / `Ctrl-a p` | Next / previous window |
| ➕ `Ctrl-a \|` | Split vertically |
| ➕ `Ctrl-a X` | Close the current split region |

- The hard part is knowing **whether you're inside screen**. ➕ `echo $STY` prints the session name inside screen, nothing outside.
- ➕ **Real-world use:** start a long job inside screen on a remote server, detach, log out, come back later with `screen -r` – it survived the disconnect. **tmux** is the modern alternative (`Ctrl-b` instead of `Ctrl-a`).

---

## 10. Regular expressions and grep

**Regex** = a text pattern mixing **literal characters** with **metacharacters** that carry instructions. **grep** = **g**lobal **r**egular **e**xpression **p**rint.

### Metacharacters

| Char | Means | Example | Matches |
|---|---|---|---|
| `.` | Any **one** character | `b.t` | bat, bit, b9t |
| `*` | **Zero or more** of the previous item | `ba*` | b, ba, baaa |
| `[ ]` | **One** character from the set / range | `[0-9]` · `[aeiou]` | a digit · a vowel |
| `[^ ]` | One character **not** in the set | `[^0-9]` | anything but a digit |
| `^` | **Start** of line | `^root` | lines beginning with root |
| `$` | **End** of line | `bash$` | lines ending with bash |
| `\` | **Escape** – next character is literal (or, in basic regex, special) | `\.` | a real dot |

**Extended regex** (`grep -E` / `egrep`) adds these without needing backslashes:

| Char | Means | Example |
|---|---|---|
| `( )` | Group | `(an)*` = "an" repeated |
| ➕ `+` | **One or more** | `[0-9]+` |
| ➕ `?` | Zero or one (optional) | `colou?r` → color, colour |
| ➕ `\|` | OR | `error\|fail` |
| ➕ `{n,m}` | Between n and m repeats | `[0-9]{3}` = exactly 3 digits |

### grep, egrep, fgrep

The banana example – a `b`, then any number of `an`, then `a`:

```bash
grep 'b\(an\)*a' fruits.txt      # basic regex: groups need backslashes – tiresome
```

```bash
egrep 'b(an)*a' fruits.txt       # extended regex: parentheses just work – same result
grep -E 'b(an)*a' fruits.txt     # ➕ modern spelling of egrep
```

Search for a string **literally**, ignoring metacharacters (e.g. a password containing `$`):

```bash
fgrep 'Pa$$w0rd*' text.txt       # $ and * treated as plain characters
grep -F 'Pa$$w0rd*' text.txt     # ➕ modern spelling of fgrep
```

⚠ `fgrep` = **fixed-string** grep (the course says "fast grep"). ➕ `egrep` / `fgrep` are deprecated in newer GNU grep (they print a warning) – use **`grep -E`** / **`grep -F`**.

Read the search pattern **from a file** (handy for long strings you search for often):

```bash
grep -f pattern.txt text.txt     # each line of pattern.txt is a pattern
grep -F -f pattern.txt text.txt  # ➕ …taken literally
```

⚠ The course implies `grep -f` reads the string literally – it doesn't: patterns from the file are still **regex** unless you add `-F`. (And never keep real passwords in plain-text files.)

### grep on its own – no `cat` needed

```bash
cat /var/log/dmesg | grep sdb1   # what we've been doing
grep sdb1 /var/log/dmesg         # same thing, one process fewer
```

| Option | Does | Example |
|---|---|---|
| `-r` | **Recursive** – every file in a directory tree | `grep -r sdb1 /var/log` |
| `-v` | **Invert** – lines that **don't** match | `grep -v 3 /var/log/dmesg` |
| `-n` | Show **line numbers** | `grep -n sdb1 /var/log/dmesg` |
| `-E` / `-F` | Extended regex / fixed string | see above |
| `-f FILE` | Patterns from a file | see above |
| ➕ `-i` | Ignore case | `grep -i error syslog` |
| ➕ `-l` | Only the **names** of matching files | `grep -rl sdb1 /var/log` |
| ➕ `-c` | **Count** matching lines | `grep -c sshd /var/log/auth.log` |
| ➕ `-w` | Whole **words** only | `grep -w eth0` |
| ➕ `-A n` / `-B n` / `-C n` | n lines **after** / **before** / **around** each match | `grep -C 3 error syslog` |

### Stripping special characters with sed

Remove every HTML tag (`<` … `>`) from a file:

```bash
sed 's/<[^>]*>//g' text.html
```

- `<[^>]*>` = a `<`, then any characters that aren't `>`, then `>`.
- Replace with nothing (`//`). `g` = **global** – every match on the line, not just the first.
- ➕ Save the result: `sed 's/<[^>]*>//g' text.html > text.txt`

---

## 11. vi / vim – the editor on every Unix box

Born when server keyboards had **no arrow, page or function keys** – so everything is done from the letter keys, hands never leave the home row. Today you'll usually get **vim** (**vi** **im**proved). Slow to learn, very fast once learned – and **an important part of the LPIC exam**.

➕ Run **`vimtutor`** – a built-in 30-minute hands-on lesson.

### The three modes

```text
                  i / I / a / o / Insert
   ┌──────────┐ ─────────────────────────► ┌──────────────┐
   │  NORMAL  │                            │    INSERT    │
   │ (command)│ ◄───────────────────────── │  type text   │
   └──────────┘            Esc             └──────────────┘
      │    ▲
    : │    │ Enter / Esc
      ▼    │
   ┌──────────────┐
   │ COMMAND-LINE │  :w  :q  :wq  :q! …
   └──────────────┘
```

| Mode | How to get there | Used for |
|---|---|---|
| **Normal / command** | Where vi **starts**; **Esc** from anywhere | Moving, deleting, copying, pasting – edit *with commands*, not by typing |
| **Insert** | `i`, `I`, `a`, `o` or the **Insert** key | Typing text (arrow keys work here) |
| **Command-line** | `:` from normal mode | Saving, quitting, file operations |

```bash
vi notes.txt            # or: vim notes.txt
```

**Lost? Press Esc** (twice if unsure) – you're back in normal mode.

### Entering insert mode

| Key | Inserts |
|---|---|
| `i` | Before the cursor |
| `I` | At the **start** of the line (⚠ the course uses uppercase `I` for plain "insert" – lowercase `i` is the usual one) |
| ➕ `a` / `A` | After the cursor / at the end of the line |
| ➕ `o` / `O` | Opens a new line below / above |

### Moving (normal mode)

| Key | Moves |
|---|---|
| `h` `j` `k` `l` | Left · down · up · right |
| `0` (zero) | Start of the line (⚠ course says the letter `o` – that opens a new line) |
| ➕ `$` | End of the line |
| ➕ `w` / `b` | Next / previous word |
| ➕ `gg` / `G` | First / last line of the file |
| ➕ `:42` | Go to line 42 |

### Editing (normal mode)

| Key | Does |
|---|---|
| `dw` | Delete word (from the cursor) |
| `d$` | Delete to the end of the line (➕ `D` does the same) |
| `dd` | Delete the whole line |
| `yy` | **Yank** (copy) the whole line |
| `p` | **Paste** after the cursor – the last deleted *or* yanked text (➕ `P` = before) |
| `u` | **Undo** the last change (➕ `Ctrl-r` = redo) |
| ➕ `x` | Delete the character under the cursor |
| ➕ `3dd` / `5yy` | Numbers repeat: delete 3 lines / copy 5 lines |

Deleting in vi is really **cutting** – `dd` then `p` moves a line.

### Searching

| Key | Does |
|---|---|
| `/text` | Search forward for "text" |
| `n` | Next match (⚠ course says uppercase `N` – that goes to the **previous** match) |
| ➕ `?text` | Search backward |
| ➕ `:%s/old/new/g` | Replace every "old" with "new" in the whole file (sed syntax!) |

### Saving and quitting

| Command | Does |
|---|---|
| `:w` | Save |
| `:w newname` | Save as a new file name |
| `:w!` | Force-save (overwrite, e.g. a read-only file you own) |
| `:q` | Quit – **only works if there are no unsaved changes** |
| `:wq` | Save **and** quit (➕ `:x` = same) |
| `:q!` | Quit **without saving** – throw the changes away |
| `ZZ` | Save and quit (normal mode, no colon) |

⚠ The course muddles these: `:wq` **saves** then quits (it doesn't refuse when changed – that's `:q`), and the "quit without saving" command is **`:q!`**, not `:wq!` (`:wq!` force-saves then quits).

➕ Handy settings: `:set number` (line numbers) · `:syntax on` (colours) · `:e!` (reload the file, dropping changes).

### ➕ Colour and a starter `.vimrc`

Vim has built-in **syntax highlighting** – it colours code, config files and logs by file type.

```vim
:syntax on              " colour for this session (normal mode, then type it)
```

Make it permanent – settings in **`~/.vimrc`** load every time vim starts:

```vim
syntax on               " colour by file type
filetype plugin indent on
set number              " line numbers
set hlsearch            " highlight search matches
set background=dark     " colours that suit a dark terminal
colorscheme desert      " built-in theme
```

…or append it from the shell:

```bash
printf 'syntax on\nfiletype plugin indent on\nset number\nset hlsearch\nset background=dark\ncolorscheme desert\n' >> ~/.vimrc
```

- **Try themes:** `:colorscheme ` + **Tab** cycles the built-ins (`desert`, `elflord`, `slate`, `habamax`, `koehler` …).
- In `.vimrc`, `"` starts a comment.

**No colour?**

| Cause | Fix |
|---|---|
| Plain `vi` on Ubuntu is often **`vim.tiny`** – no highlighting | `sudo apt install vim` |
| File type not recognised (e.g. no extension) | `:set filetype=sh` (or `yaml`, `python` …) |
| Terminal not advertising colour | `echo $TERM` → should be like `xterm-256color` |
| `sudo vim` uses **root's** `.vimrc`, not yours | Edit as root with your settings: `sudoedit file` (or `sudo -e file`) |

### Other editors

- **nano** – simple terminal editor with shortcuts listed at the bottom (`^` = Ctrl): `Ctrl-O` save · `Ctrl-X` exit (asks to save) · `Ctrl-K` cut line · `Ctrl-U` paste · `Ctrl-W` search.
- **Gedit** – GUI editor with syntax highlighting for bash and most languages.
- Office suites (LibreOffice) are no good for config files – you need **plain text**.

---

## Quick revision

| Topic | Commands |
|---|---|
| Shells | `bash` · `sh` · `exit` · `echo $0` |
| Variables | `name=value` · `echo $name` · `unset name` · `$USER` · `$PWD` · `uname -a` |
| Environment | `set` (all + functions) · `env` (exported only) · `export name` (→ child processes) |
| Help | `man <cmd>` · `man <section> <name>` · `/search` · `apropos <word>` · `history` · `~/.bash_history` |
| View | `cat -n` · `cat -A` · `less` · `more` · `head` · `tail -n` · `tail -f` · `nl` · `wc` · `od -a` / `-c` |
| Format | `expand -t` · `unexpand` · `fmt -w` · `pr -d` · `pr -l` |
| Fields | `cut -d: -f1` · `paste` · `paste -s` · `join` |
| Order | `sort` · `-n` · `-r` · `uniq` · `uniq -u` (sort first!) |
| Transform | `tr a-z A-Z` · `sed 's/old/new/'` · `sed '/pattern/d'` |
| Split | `split -l N file` (default 1,000 lines → `xaa`, `xab` …) |
| Files | `ls -l` · `touch` · `mkdir -p` · `cp -r` · `mv` · `file` · `rm` · `rm -r` · `rm -i` · `rmdir` |
| Globbing | `?` = one char · `*` = any chars · ➕ `[abc]` / `[0-9]` |
| tar | `-cvf arch.tar files` · `-czvf arch.tar.gz` · `-rvf` (append) · `-xvf` · ➕ `-tvf` · archive name right after `f` |
| Compression | `gzip` / `gunzip` · `bzip2` · `xz` |
| cpio | `ls \| cpio -o > a.cpio` · `find … \| cpio -o \| gzip > a.cpio.gz` · ➕ `cpio -id < a.cpio` |
| dd | `dd if=/dev/sdb1 of=/mnt/drive/sdb1.img` (check with `lsblk` first!) |
| Streams | 0 stdin · 1 stdout · 2 stderr · `>` · `>>` · `2>` · `\|` · `tee` · ➕ `2>&1` · `< file` |
| xargs | `find … \| xargs grep -l text` · ➕ `-print0 \| xargs -0` · `-I {}` · `-n 1` · `-P 4` · `-r` |
| Processes | `ps` · `ps aux` · `pgrep -u root sshd` · `top` · `free -h` · `uptime` |
| Kill | `kill PID` (15) · `kill -9 PID` · `killall name` · `pkill pattern` · signals 1 HUP · 2 INT · 9 KILL · 15 TERM |
| Jobs | `cmd &` · `jobs` · `fg %1` · Ctrl-Z · `bg %1` · `nohup cmd &` |
| Priority | nice -20 (greedy) … 0 (default) … +19 (nicest) · PR = 20 + NI · `nice -10 cmd` (+10) · `nice --10 cmd` (-10) · `renice -10 -p PID` · `renice 10 -u user` · `-g group` · `ps -elf` |
| screen | `screen` · `screen -ls` · `screen -x` / `-r` · Ctrl-a `c` new · `d` detach · `S` split · `Tab` switch · `\` quit all |
| Regex | `.` one char · `*` zero+ · `[ ]` set · `^` start · `$` end · `\` escape · ERE: `( )` ➕ `+ ? \| {n}` |
| grep | `grep 'b\(an\)*a'` · `egrep` / `grep -E 'b(an)*a'` · `fgrep` / `grep -F` (literal) · `-f file` · `-r` · `-v` · `-n` |
| sed strip tags | `sed 's/<[^>]*>//g' file.html` (`g` = every match) |
| vi modes | normal (start, Esc) · insert (`i` `I` Insert) · command-line (`:`) |
| vi keys | `h j k l` · `0` · `dw` · `d$` · `dd` · `yy` · `p` · `u` · `/text` · `n` |
| vi save/quit | `:w` · `:w name` · `:w!` · `:q` · `:wq` · `:q!` · `ZZ` |

### Exam-style check questions
1. What does bash stand for? → Bourne Again SHell
2. Create a variable `colour` with the value `red`, then print it? → `colour=red` then `echo $colour`
3. `set` vs `env`? → `set` shows all shell variables + functions; `env` shows only exported (environment) variables
4. How do you make a variable visible to child shells? → `export name`
5. Remove a variable? → `unset name`
6. Which man section holds file formats like `/etc/passwd`? → 5
7. Which man section holds system administration commands? → 8
8. Find commands related to "partition" when you don't know the name? → `apropos partition` (or `man -k`)
9. Print only the usernames from `/etc/passwd`? → `cut -d: -f1 /etc/passwd`
10. Watch a log file for new lines as they arrive? → `tail -f /var/log/syslog`
11. Sort numbers largest first? → `sort -nr`
12. Why might `uniq` miss duplicates? → it only compares adjacent lines – `sort` first
13. Convert a file to uppercase? → `cat file | tr a-z A-Z`
14. Replace "dog" with "horse" using sed? Delete lines containing "dog"? → `sed 's/dog/horse/'` · `sed '/dog/d'`
15. Which text tool creates new files by default, and what are they called? → `split` → `xaa`, `xab` …
16. Show tabs and line endings in a file? → `cat -A` (tabs `^I`, ends `$`) or `od -c` (`\t`, `\n`)
17. Safely delete every `.tmp` file `find` locates, even with spaces in the names? → `find . -name "*.tmp" -print0 | xargs -0 rm -f`
18. Create `/opt/app/data/logs` when `/opt/app` doesn't exist yet? → `mkdir -p /opt/app/data/logs`
19. Copy a directory with everything inside it? → `cp -r`
20. Files `file1`, `file2`, `file22` – what does `rm file?` delete? → `file1` and `file2` (`?` = exactly one character)
21. Create a gzip-compressed tar archive of the current directory? → `tar -czvf arch.tar.gz *`
22. In a `tar` command, what must come immediately after `f`? → the archive file name
23. Extract a tar archive? → `tar -xvf arch.tar`
24. Which archiver takes its list of files from stdin? → `cpio` (e.g. `find … | cpio -o > a.cpio`)
25. Make an exact image of partition `sdb1`? → `dd if=/dev/sdb1 of=/path/sdb1.img`
26. File descriptor numbers for stdin, stdout, stderr? → 0, 1, 2
27. `>` vs `>>`? → overwrite vs append
28. Send only error messages to a file? → `cmd 2> errors`
29. Display output on screen and save it to a file at the same time? → `cmd | tee file`
30. List every process on the system? → `ps aux`
31. Get the PID of `sshd` processes owned by root? → `pgrep -u root sshd`
32. Show memory usage in human-readable units? → `free -h`
33. What signal does `kill` send by default? → 15 (SIGTERM)
34. Which signal force-kills a process and can't be ignored? → 9 (SIGKILL)
35. Which signal is the same as pressing Ctrl-C? → 2 (SIGINT)
36. `killall` vs `kill`? → `killall` targets processes by name, `kill` by PID
37. Why be careful with `pkill ssh`? → it matches part of the name, so it also kills `sshd`
38. Start a command in the background? → put `&` after it
39. Pause the foreground job, then resume it in the background? → Ctrl-Z, then `bg %1`
40. Bring job 1 back to the foreground? → `fg %1`
41. Keep a command running after you close the shell? → `nohup cmd &`
42. In screen: detach, list sessions, reattach? → Ctrl-a d · `screen -ls` · `screen -x` (or `-r`)
43. In screen: new window, split horizontally? → Ctrl-a c · Ctrl-a S
44. Range and default of the nice value? Which end is higher priority? → -20 to +19, default 0; -20 = highest priority
45. A process has NI 19 – what's its PR in top? → 39 (PR = 20 + NI)
46. Start `apt-get` with a nice value of 10? With -10? → `nice -10 apt-get …` · `nice --10 apt-get …` (or `-n 10` / `-n -10`)
47. Change running PID 1234 to a nice value of -10? → `renice -10 -p 1234`
48. Raise the nice value of every process owned by user ubuntu to 10? → `renice 10 -u ubuntu`
49. Who can lower a process's nice value? → only root
50. Which `ps` switch shows nice values? → `ps -elf` (NI column)
51. What does grep stand for? → global regular expression print
52. Regex: what do `.`, `*`, `^` and `$` mean? → any one character · zero or more of the previous · start of line · end of line
53. Why use `egrep` (`grep -E`)? → extended regex – `( )` and friends work without backslash escapes
54. Search for a string containing `$` literally? → `fgrep` / `grep -F`
55. Read the search pattern from a file? → `grep -f patternfile target`
56. Search every file under `/var/log` for "sdb1"? → `grep -r sdb1 /var/log`
57. Show lines that do NOT contain "3", with line numbers? → `grep -vn 3 file`
58. Strip HTML tags from a file? → `sed 's/<[^>]*>//g' file.html`
59. Name vi's three modes. Which does it start in? → normal (command), insert, command-line – starts in normal
60. In vi: delete a line, copy a line, paste, undo? → `dd` · `yy` · `p` · `u`
61. In vi: delete to the end of the line? Delete a word? → `d$` · `dw`
62. In vi: move left / down / up / right? → `h` / `j` / `k` / `l`
63. In vi: save; save and quit; quit without saving? → `:w` · `:wq` (or `ZZ`) · `:q!`
64. In vi: search for "error", then jump to the next match? → `/error` then `n`
