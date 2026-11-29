# LPIC-1 101 – Partitions and Filesystems – Cheat Sheet

**!!! Warning !!! : Resiszeing or Reformatting media in a rush , intoxicated or anhythign elses , is dangerous. Read the docs three times to be clear on what you are about to do .** 

Partitioning, formatting, checking and mounting disks; permissions and ownership; the filesystem hierarchy; finding files; links; disk quotas.

> ➕ = not in the course, added for real-world use. ⚠ = correction to what the course says.
>
> ⚠ **Every partitioning / formatting / `dd` / `fsck` command here can destroy data.** Confirm the device name (`lsblk`) before you press Enter – and never do it tired, distracted or panicking.

---

## 1. Partitioning – MBR vs GPT

A new (or repurposed) disk needs **a partition** (where the data lives on the disk) and **a filesystem** (how the blocks are organised).

|               | **MBR** (Master Boot Record)                                                    | **GPT** (GUID Partition Table)                  |
| ------------- | ------------------------------------------------------------------------------- | ----------------------------------------------- |
| Era           | Old – the original PC scheme                                                    | Modern (common since ~2010)                     |
| Max disk size | **2 TB**                                                                        | Effectively unlimited (zettabytes)              |
| Partitions    | **4 primary** – one can be **extended**, subdivided into **logical** partitions | 128 by default, no primary/extended distinction |
| Firmware      | BIOS                                                                            | UEFI (Windows needs UEFI to *boot* from GPT)    |

### Tools

| Tool | Best for |
|---|---|
| `fdisk` | MBR disks (⚠ course says MBR-only – modern `fdisk` handles **GPT** fine too) |
| `gdisk` | GPT disks – menus mimic fdisk |
| `parted` | Both; scriptable. **GParted** = its GUI |

```bash
lsblk                     # find the right device first! (⚠ course says "lsblock")
sudo fdisk -l             # ➕ every disk's partition table, read-only
```

### fdisk walkthrough

```bash
sudo fdisk /dev/sdc       # open the disk (the whole disk, not sdc1)
```

| Key | Does |
|---|---|
| `m` | Help menu |
| `p` | **Print** the current partitions |
| `l` | **List** partition type codes |
| `n` | **New** partition → primary / extended → number → start / end (defaults are usually fine) |
| `t` | Set the partition **type** |
| `w` | **Write** changes to disk – nothing happens until this! |
| `q` | **Quit without saving** – safe escape hatch |

Partition type codes (MBR) to know:

| Code | Type |
|---|---|
| **82** | Linux **swap** |
| **83** | Linux (standard data) |
| **85** | Linux **extended** |
| ➕ 8e | Linux LVM |

### parted / gdisk

```bash
sudo parted /dev/sdc      # then: help · print · mkpart · resizepart · name · rm · quit
sudo gdisk /dev/sdc       # same keys as fdisk (? for help)
```

Most commands take the **partition number** plus any parameters.

---

## 2. Formatting – making a filesystem

```bash
sudo mkfs -t ext4 /dev/sdc1      # ⚠ course writes "mkfd" – it's mkfs
sudo mkfs.ext4 /dev/sdc1         # ➕ same thing, shorter
```

```bash
sudo mkswap /dev/sdc2            # format as swap
sudo swapon /dev/sdc2            # ➕ start using it
```

```bash
sudo mkreiserfs /dev/sdc1        # ReiserFS (⚠ deprecated – removed from Linux 6.13+)
```

⚠ The course says run `df` to find the drive designation – `df` only shows **mounted** filesystems. For a new, unformatted partition use **`lsblk`**, `sudo fdisk -l` or `sudo blkid`.

### Filesystem types

| Type | Journaled | Notes |
|---|---|---|
| **ext2** | ❌ | The foundation of the ext family. Still fine where journaling isn't needed (small `/boot`, USB sticks) |
| **ext3** | ✅ | ext2 + journal |
| **ext4** | ✅ | Most common Linux default. Files up to **16 TB** |
| **ReiserFS** | ✅ | Claimed stability – now obsolete |
| **Btrfs** | ✅ | ("Better FS" / "butter FS") ➕ copy-on-write, snapshots, built-in RAID |
| **XFS** | ✅ | 64-bit, excellent with **large files / filesystems** (RHEL default) |
| **VFAT** | ❌ | FAT32 with long file names – Windows-compatible, used for the **EFI boot partition** and USB sticks |

**Journaling** = keep a record of pending filesystem changes so recovery after a crash is fast and reliable.

---

## 3. Monitoring space and inodes

| Command                   | Shows                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| `df`                      | Every **mounted** filesystem: size, used, available                                        |
| `df -h`                   | …in human-readable units (⚠ lowercase `-h`; course writes `-H`, which uses powers of 1000) |
| `df -T`                   | …plus each filesystem's **type**                                                           |
| `df -i`                   | **Inode** (index node ) usage instead of space (⚠ lowercase `-i`)                          |
| `du -h`                   | Disk usage of the current directory **and every subdirectory**                             |
| `du -s`                   | Just the **total** (➕ `du -sh *` = total per item, great for finding the space hog)        |
| `sudo dumpe2fs /dev/sda1` | ext2/3/4 details: volume name, last mount point, features, state                           |

**Inode** (index node) = the data structure describing a file or directory (owner, permissions, where its blocks are). The number of inodes is **fixed when the filesystem is created** – millions of tiny files can exhaust them while `df -h` still shows free space. `df -i` reveals it.

```bash
du -sh /var/* | sort -h          # ➕ which directory under /var is biggest?
```

### ➕ df vs du – which one when?

| | **`df`** (disk free) | **`du`** (disk usage) |
|---|---|---|
| Question | "How full is each **filesystem**?" | "How much space do these **files / directories** take?" |
| Looks at | The whole partition – the filesystem's own totals (superblock) | Walks the directory tree and **adds up** every file |
| Scope | Every mounted filesystem at once | The path you give it |
| Speed | Instant | Can be slow on big trees |
| Use it to | Spot that a disk is nearly full | Find **what's** filling it |

**Workflow – `df` says something's full, `du` finds out what:**

1. Which filesystem is full?

```bash
df -h
```

```text
Filesystem  Size  Used Avail Use% Mounted on
/dev/sda2   468G  441G  4.1G  99% /
```

2. Drill down until you find the culprit:

```bash
sudo du -sh /var/* | sort -h
```

```text
1.2G  /var/cache
3.8G  /var/lib
212G  /var/log      ← there it is
```

Handy variants:

```bash
sudo du -h --max-depth=1 / | sort -h   # one level at a time from the top
sudo du -xsh /                          # -x = stay on this filesystem (skip /proc, other mounts)
```

**Why `df` and `du` disagree** (df usually shows *more* used):

| Cause | What's happening | Fix / check |
|---|---|---|
| **Deleted but still open** (most common) | `rm` a big log while a program still has it open → the name's gone so `du` can't see it, but the space isn't freed until the program closes it | `sudo lsof +L1` lists them · restart that service · next time **empty** instead of delete: `> /var/log/big.log` |
| **Reserved blocks** | ext4 keeps ~**5%** for root – `df` counts it as unavailable, no file owns it | `sudo tune2fs -l /dev/sda2 \| grep -i reserved` |
| **Hidden under a mount point** | Files written to `/data` *before* a disk was mounted there are covered by the mount – invisible to `du`, still using the parent filesystem | Unmount (or bind-mount `/` elsewhere) and look |
| **Filesystem overhead** | Journal, inode tables, metadata – counted by `df`, not by `du` | Normal – nothing to fix |

---

## 4. Maintenance and repair

### Preventive – tune2fs (ext2/3/4)

| Command | Does |
|---|---|
| `sudo tune2fs -c 40 /dev/sda1` | Force a check every **40 mounts** |
| `sudo tune2fs -i 1m /dev/sda1` | …or at least every **1 month** (`d` / `w` / `m`) |
| `sudo tune2fs -j /dev/sda1` | Add a **journal** → ext2 becomes ext3 |
| `sudo tune2fs -L data /dev/sda1` | Set the volume **label** |
| ➕ `sudo tune2fs -c -1 /dev/sda1` | Disable mount-count checks (`-i 0` disables the time-based one) |
| ➕ `sudo tune2fs -C 39 /dev/sda1` | Set the **current** mount count – e.g. to force a check at next boot |
| ➕ `sudo tune2fs -l /dev/sda1` | List the superblock settings (counts, label, reserved blocks …) |

Equivalents for other filesystems: `reiserfstune`, `xfs_admin`, `xfs_info`.

➕ For the wider toolkit – SMART, TRIM, log rotation, RAID checks, snapshots, fstab safety – see **[Preventive Maintenance Cheat Sheet](Preventive%20Maintenance%20Cheat%20Sheet.md)**.

#### ➕ What counts as a "mount"?

Each time the filesystem is **attached to the directory tree**:
- at **every boot** (filesystems in `/etc/fstab`), and
- every **manual mount** – `sudo mount /dev/sdc1 /mnt/usb`, or a USB stick being auto-mounted.

A server rebooted daily clocks **one mount a day** on its root filesystem. A remount (`mount -o remount`) **doesn't** count.

The superblock keeps a **mount count** – +1 per mount, reset to 0 by a successful fsck:

```bash
sudo tune2fs -l /dev/sda1 | grep -iE 'mount count|check'
```

```text
Mount count:              17
Maximum mount count:      40
Last checked:             Sun Nov  2 09:14:03 2026
Check interval:           2592000 (1 month)
```

When **mount count reaches the maximum** *or* the **check interval** passes (whichever first), `fsck` runs **at the next boot**, before the filesystem is mounted.

- The check only happens **at boot**, and only for filesystems whose **pass** field (6th column) in `/etc/fstab` is `1` or `2`. Hitting the count on a manually mounted USB stick just flags it for the next fsck you run.
- **Modern ext4 usually has it switched off** – `mkfs.ext4` sets the maximum to **-1** (disabled) because journaling makes routine forced checks mostly unnecessary, and a surprise fsck of a big disk delays boot. The course's "every 40 mounts" is the classic exam example, and still sensible for a disk you suspect is corruption-prone.

### Repair – fsck

⚠ **Unmount first** – never run fsck on a mounted filesystem.

```bash
sudo umount /dev/sdc1
sudo fsck /dev/sdc1              # check, then offer fixes (calls the right e2fsck/fsck.vfat …)
```

```bash
sudo e2fsck /dev/sdc1            # the ext2/3/4-specific checker
sudo e2fsck -f /dev/sdc1         # ➕ force a check even if it looks clean
```

**Corrupted superblock** (the block describing the whole filesystem) – ext keeps backup copies:

```bash
sudo dumpe2fs /dev/sdc1 | grep -i superblock   # ➕ find the backup locations
sudo e2fsck -b 32768 /dev/sdc1                  # repair using the backup at block 32768
```

⚠ It's lowercase **`-b`** followed by a **block number**, not "the absolute location of a superblock file".

⚠ **Dirty bit** – in fsck terms it means the filesystem **wasn't cleanly unmounted** (pulled out, crashed), so it might be inconsistent. Letting fsck check and clear it is normal. (The course's "memory changed but not saved" describes dirty pages in RAM – related idea, different thing.)

### debugfs – low-level shell (ext2/3/4)

```bash
sudo debugfs /dev/sdc1           # read-only by default (➕ -w to allow changes)
```

Inside: `?` = command list · `stat <file>` = inode details · `ls` · `mkdir` · `rm` · `write <src> <dest>` = copy a file in from another filesystem · `q` = quit.

---

## 5. Mounting

A device isn't usable by software until it's **mounted** – attached to a directory (the **mount point**) in the file tree. By convention mount points live under **`/mnt`** or **`/media`**.

1. Find the device:

```bash
lsblk
```

2. Create a mount point:

```bash
sudo mkdir /mnt/usbdrive
```

3. Mount it:

```bash
sudo mount /dev/sdc1 /mnt/usbdrive
ls /mnt/usbdrive                 # the drive's files appear here
```

4. Unmount before removing the drive:

```bash
sudo umount /mnt/usbdrive        # umount – NOT "unmount"
```

```bash
sudo mount -t vfat /dev/sdc1 /mnt/usbdrive   # name the type if mount can't detect it
```

⚠ The course says `mount -A` "tries all types in fstab". The real option is **`mount -a`**: mount **everything listed in `/etc/fstab`** (what happens at boot). Leave out `-t` and mount auto-detects the type.

➕ Errors like *target is busy* when unmounting = something is still using it (a shell `cd`'d into it, an open file). Find it with `lsof /mnt/usbdrive` or `fuser -m /mnt/usbdrive`.

### /etc/fstab – mounts that survive a reboot

A manual `mount` disappears at shutdown. Entries in **`/etc/fstab`** are mounted at **every boot** (and by `mount -a`). `#` lines are comments.

```text
# <device>                                <mount point>  <type>  <options>          <dump> <pass>
UUID=0a3407de-014b-458b-b5c1-848e92a327a3  /              ext4    errors=remount-ro  0      1
UUID=7C2A-1F3B                             /boot/efi      vfat    umask=0077         0      1
UUID=5e1f...                               /data          xfs     defaults,nofail    0      2
```

| Field | Means |
|---|---|
| Device | Best as **UUID=** (stable even if `sdb` becomes `sdc`) – ➕ get it with `sudo blkid` |
| Mount point | Where it appears (`/` = root) |
| Type | ext4, xfs, vfat, swap … |
| ➕ Options | `defaults`, `ro`, `noexec`, `nofail` (don't hang boot if missing), `usrquota` … |
| ➕ Dump | Legacy backup flag – almost always `0` |
| ➕ Pass | fsck order at boot: `1` = root, `2` = others, `0` = never |

➕ Test a new fstab line **before** rebooting – a typo can stop the machine booting:

```bash
sudo mount -a && findmnt /data
```

### AWS – EBS volumes

An **EBS** (Elastic Block Store) volume looks like a physical disk to the instance – attach it in the console, then mount it the normal way. ⚠ **Device names differ**: attached as `/dev/sdf`, it may appear as `/dev/xvdf` or (Nitro instances) **`/dev/nvme1n1`** – always check `lsblk`.

```bash
lsblk                                   # spot the new, empty disk
sudo mkfs -t xfs /dev/nvme1n1           # ⚠ NEW volumes only – this erases it
sudo mkdir /data && sudo mount /dev/nvme1n1 /data
```

---

## 6. Permissions and ownership

### Reading `ls -l`

```text
drwxrwxr-x  2  ubuntu  ubuntu  4096  Nov 29 10:00  projects
-rw-rw-r--  1  ubuntu  ubuntu  8192  Nov 29 10:00  s3cmd-1.5.2.tar.gz
│└┬┘└┬┘└┬┘  │  │       │
│ │  │  │   │  owner   group
│ │  │  │   └ number of hard links
│ │  │  └ o = others
│ │  └ g = group
│ └ u = user (owner)
└ type: d = directory · - = file · l = symlink
```

| Letter | File | Directory |
|---|---|---|
| **r** (4) | Read contents | List contents |
| **w** (2) | Change / overwrite | Create, delete, rename entries inside |
| **x** (1) | Run as a program | Enter it (`cd`) |

### Octal notation

**Each digit** is the **sum** for one class: r = 4, w = 2, x = 1 → 0 to 7.

| Symbolic | Sum | Octal |
|---|---|---|
| `rwx` | 4+2+1 | 7 |
| `rw-` | 4+2 | 6 |
| `r-x` | 4+1 | 5 |
| `r--` | 4 | 4 |

So `drwxrwxr-x` = **775** and `-rw-rw-r--` = **664**. ⚠ The course says "three numbers which must add up to seven" – it's each digit that's **at most** 7.

### chmod – change permissions

```bash
chmod 666 file          # octal: rw for everyone
chmod 775 dir           # rwx owner + group, r-x others
```

```bash
chmod o-w file          # symbolic: remove write from others
chmod o+w file          # add it back
chmod g+x script.sh     # add execute for the group
chmod u=rw,go=r file    # ➕ set exactly: = replaces
```

Symbolic form: **who** (`u` `g` `o` `a`=all) · **op** (`+` add, `-` remove, `=` set) · **what** (`r` `w` `x`).

### chown / chgrp – change owner and group

```bash
sudo chown steve file              # new owner
sudo chown steve:devs file         # new owner and group
sudo chown -R steve:devs dir/      # recursive – everything inside too
sudo chgrp devs file               # group only
```

⚠ Recursive is **uppercase `-R`** (the course says `-r`, which chown rejects). `sudo` is needed to give files away.

### Special bits – SUID, SGID, sticky

| Bit | Octal | Set with | On a file | On a directory | Shows as |
|---|---|---|---|---|---|
| **SUID** | **4**000 | `chmod u+s` | Runs with the **owner's** rights | – | `s` in user x spot |
| **SGID** | **2**000 | `chmod g+s` | Runs with the **group's** rights | ➕ New files **inherit the directory's group** (shared team folders) | `s` in group x spot |
| **Sticky** | **1**000 | `chmod +t` | – | Users can only delete **their own** files | `t` in others x spot |

- **SUID example:** `/usr/bin/passwd` is `-rwsr-xr-x` owned by root – any user can change their own password, which means writing to `/etc/shadow`, which only root can.
- **Sticky example:** ➕ `/tmp` is `drwxrwxrwt` – everyone can write, nobody can delete others' files.
- **Lowercase vs uppercase:** `s`/`t` = bit set **and** execute set. `S`/`T` = bit set but **no** execute underneath (usually a mistake – that's why the course's test file showed `S`).
- ⚠ The course calls the group bit "GUID" – it's **SGID** (set group ID).

Octal: put the special digit **in front**:

```bash
chmod 4755 /usr/local/bin/tool     # SUID + rwxr-xr-x
chmod 2775 /srv/team               # SGID + rwxrwxr-x
chmod 1777 /srv/shared             # sticky + rwxrwxrwx (like /tmp)
```

➕ Security: find every SUID program on the system (an attacker's favourite target):

```bash
sudo find / -perm -4000 -type f 2>/dev/null
```

### umask – default permissions for new files

The umask is **subtracted** from the base permissions: **666** for files, **777** for directories.

| umask | New files | New directories | Typical for |
|---|---|---|---|
| **0002** | 664 `rw-rw-r--` | 775 `rwxrwxr-x` | Normal users (Ubuntu) |
| **0022** | 644 `rw-r--r--` | 755 `rwxr-xr-x` | root |
| ➕ 0077 | 600 `rw-------` | 700 `rwx------` | Private |

```bash
umask           # show current value (the leading 0 is the special-bits digit)
umask 0022      # change it – this shell only, this user only
```

⚠ The course says 0022 produces 755 objects – that's **directories**; new **files** get **644** (files never get execute by default).

Make it permanent: ➕ `~/.bashrc` (one user), or system-wide in **`/etc/profile`** or **`/etc/login.defs`** (⚠ course says "login.devs").

---

## 7. The Filesystem Hierarchy Standard (FHS)

The same files live in the same places on (almost) every distro – which makes scripts and software portable.

| Directory | Contains |
|---|---|
| `/bin` | Essential command binaries (`cp`, `rm`, `bash`) |
| `/boot` | Kernels + initrd – what's needed to boot |
| `/dev` | Device files (disks, partitions, terminals) |
| `/etc` | System **configuration** (`fstab`, `group` …) |
| `/etc/opt` | Config for packages in `/opt` |
| `/etc/skel` | Template files copied into each **new user's home** |
| `/home` | Users' personal files |
| `/lib` | Shared **libraries** for `/bin` + `/sbin` and boot (⚠ course says "shared directories") |
| `/media` · `/mnt` | Mount points for removable / temporary filesystems |
| `/opt` | Optional add-on software packages |
| `/proc` | Pseudo-filesystem: running processes + kernel info |
| `/root` | **root's** home directory (not `/home/root`) |
| `/run` | Runtime data – **wiped at boot** |
| `/sbin` | Essential **system** binaries (`fsck`, `shutdown`, `route`) |
| `/srv` | Data **served** by this system (web, FTP) – many distros use `/var/www` instead |
| `/sys` | Hardware / kernel information (sysfs) |
| `/tmp` | Temporary files – may be cleared at boot (⚠ course says "/temp") |
| `/usr` | Read-only user programs + data: `/usr/bin`, `/usr/sbin`, `/usr/lib`, `/usr/share` (shared data, docs, man pages), `/usr/src` (source code), ➕ `/usr/local` (software you install yourself) |
| `/var` | **Variable** data that changes constantly: `/var/cache`, `/var/lib` (state), `/var/log`, `/var/mail` |

On modern distros `/bin` → `/usr/bin`, `/sbin` → `/usr/sbin` and `/lib` → `/usr/lib` are **symlinks** ("merged /usr"), so each pair is interchangeable.

---

## 8. Finding files

### find – live search, very flexible, slower

```bash
sudo find /etc -name "*.conf"     # files under /etc ending .conf
sudo find / -name fstab           # whole system – slow (walks every directory)
```

⚠ **Quote the pattern** (`"*.conf"`) – unquoted, the shell may expand `*.conf` against your current directory before find sees it.

➕ More filters:

```bash
find /var/log -mtime -1           # modified in the last day
find / -size +100M 2>/dev/null    # bigger than 100 MB
find /home -user steve            # owned by steve
find . -type d -empty             # empty directories
```

### locate – instant, from a database

```bash
locate fstab                      # answers in a second
sudo updatedb                     # rebuild the database (settings: /etc/updatedb.conf)
```

`locate` reads a **pre-built database** instead of walking the disk – fast, but it won't see files created since the last `updatedb` (usually run daily by cron). ➕ May need `sudo apt install plocate`.

### whereis, which, type

| Command | Shows |
|---|---|
| `whereis cp` | Binary, man page **and** source locations (same as `whereis -bms`) |
| `whereis -b cp` | Just the **b**inary (`-m` = manual, `-s` = source) |
| `which cp` | The binary that runs (first match in `$PATH`) |
| `type ls` | How the shell will run it – alias, built-in, function or file (e.g. *ls is aliased to `ls --color=auto`*) |

---

## 9. Links and inodes


![[Pasted image 20261129125103.png]]

- A **copy** (`cp`) = two independent files, two inodes – editing one doesn't touch the other.
- A **link** = another name for the same file – edit through either and you're editing the same data.

| | **Symbolic link** (symlink) | **Hard link** |
|---|---|---|
| Create | `ln -s TARGET LINKNAME` | `ln TARGET LINKNAME` |
| Inode | Its **own** inode – it just stores a **path** | **Shares** the target's inode – same file, two names |
| `ls -l` | `l` at the start, `link -> target` at the end | Looks like an ordinary file; link count > 1 |
| Delete the original | Link **breaks** ("dangling" – points at nothing) | Data **survives** until the last name is deleted |
| Across filesystems | ✅ | ❌ same filesystem only |
| Link to a directory | ✅ | ❌ |

⚠ The course says deleting the parent removes the linked version – no: a symlink is left **dangling**, and with hard links there is no "parent" – the data stays while any name remains.

```bash
ln -s /usr/bin/cp ~/cp            # symlink in home pointing at the cp binary
ls -l ~/cp                        # lrwxrwxrwx … /home/ubuntu/cp -> /usr/bin/cp
```

```bash
ln ~/stuff1 ~/files/stuff1        # hard link – no -s
ls -li ~/stuff1 ~/files/stuff1    # ➕ -i shows inode numbers: identical
```

⚠ The course says links always need full paths. Absolute paths are the **safe habit** for symlinks (a relative target is resolved from the **link's** location, not yours) – but they aren't required.

Linux uses symlinks itself, e.g. `ls -l /usr/bin/vi` → `/etc/alternatives/vi` → `/usr/bin/vim.basic` (⚠ course says "vin.basic").

```bash
readlink -f /usr/bin/vi           # ➕ follow the whole chain to the real file
```

---

## 10. Disk quotas

Limit how much space (or how many files) each **user** or **group** may use.

| Limit | Behaviour |
|---|---|
| **Hard** | A wall – any write over it **fails** |
| **Soft** | May be exceeded for a **grace period** (default **7 days**), then enforced like a hard limit |
| Blocks vs inodes | Limit by **space** (blocks) or by **number of files** (inodes) |
| `0` | No limit |

**Setup:**

1. Install the tools (➕ `sudo apt install quota`).
2. Add `usrquota,grpquota` to the filesystem's options in **`/etc/fstab`**:

```text
UUID=…   /home   ext4   defaults,usrquota,grpquota   0   2
```

3. Make it take effect – reboot, or ➕ just remount:

```bash
sudo mount -o remount /home
```

4. Build the quota files (`aquota.user`, `aquota.group`):

```bash
sudo quotacheck -avmug        # a=all · v=verbose · m=don't remount read-only · u=users · g=groups
```

5. Switch quotas on:

```bash
sudo quotaon -av
```

**Day-to-day:**

| Command | Does |
|---|---|
| `sudo repquota -a` | **Report** usage + limits for every user/group |
| `sudo edquota -u steve` | Edit a **user's** limits (opens vi – `i` to edit, `Esc` `:wq` to save) |
| `sudo edquota -g devs` | Edit a **group's** limits |
| `sudo edquota -t` | Edit the soft-limit **grace period** |
| `sudo quotaoff -av` | Switch quotas off |
| ➕ `quota -u steve` | Show one user's usage |
| ➕ `sudo setquota -u steve 900000 1000000 0 0 /home` | Set limits without an editor (soft/hard blocks, soft/hard inodes) |

---

## Quick revision

| Topic | Commands / facts |
|---|---|
| MBR vs GPT | MBR: 4 primary (1 extended → logicals), 2 TB max · GPT: 128 partitions, huge disks, UEFI |
| Partition tools | `fdisk` (`m p l n t w q`) · `gdisk` · `parted` · types 82 swap / 83 Linux / 85 extended |
| Format | `mkfs -t ext4 /dev/sdX1` · `mkfs.ext4` · `mkswap` · `mkreiserfs` |
| FS types | ext2 (no journal) · ext3/ext4 (journal) · ReiserFS · Btrfs · XFS (big files) · VFAT |
| Space | `df -h` · `df -T` · `df -i` (inodes) · `du -sh` · `dumpe2fs` |
| df vs du | `df` = how full is the filesystem · `du` = what's using it · mismatch → `lsof +L1` (deleted-but-open), 5% reserved, hidden under mounts |
| Maintenance | `tune2fs -c 40` · `-i 1m` · `-j` (add journal) · `-L label` · `xfs_admin` · `reiserfstune` |
| Repair | unmount → `fsck` · `e2fsck` · `e2fsck -b <backup-superblock>` · `debugfs` |
| Mount | `mkdir /mnt/x` · `mount /dev/sdX1 /mnt/x` · `mount -t vfat` · `umount` · `mount -a` · `lsblk` |
| fstab | device (UUID=) · mount point · type · options · dump · pass – read at boot |
| Permissions | r4 w2 x1 · u/g/o · `chmod 755` · `chmod o-w` · `chown -R user:group` · `chgrp` |
| Special bits | SUID 4 `u+s` · SGID 2 `g+s` · sticky 1 `+t` · e.g. `chmod 1777 dir` |
| umask | subtract from 666 (files) / 777 (dirs) · 0002 → 664/775 · 0022 → 644/755 · `/etc/profile`, `/etc/login.defs` |
| FHS | `/etc` config · `/var` changing data · `/usr` read-only programs · `/opt` add-ons · `/srv` served data · `/run` + `/tmp` temporary · `/etc/skel` new-user template |
| Find | `find /etc -name "*.conf"` · `locate` + `updatedb` · `whereis` (-b -m -s) · `which` · `type` |
| Links | `ln -s target link` (symlink, own inode, can dangle) · `ln target link` (hard, shared inode) · `ls -li` |
| Quotas | fstab `usrquota,grpquota` · `quotacheck -avmug` · `quotaon -av` · `repquota -a` · `edquota -u/-g/-t` · `quotaoff` |

### Exam-style check questions
1. Maximum primary partitions on an MBR disk, and its size limit? → 4 (one can be extended) · 2 TB
2. Which partitioning tools suit GPT disks? → `gdisk`, `parted` (and modern `fdisk`)
3. In fdisk: print partitions, new partition, change type, save, quit without saving? → `p` · `n` · `t` · `w` · `q`
4. MBR type codes for Linux swap and standard Linux? → 82 · 83
5. Create an ext4 filesystem on `/dev/sdc1`? → `mkfs -t ext4 /dev/sdc1` (or `mkfs.ext4`)
6. Prepare a partition for swap? → `mkswap /dev/sdX`
7. What does journaling give you? → fast, reliable recovery after a crash
8. Which ext version first added journaling? → ext3
9. Show filesystem types alongside disk usage? → `df -T`
10. `df -h` shows free space but you can't create files – what do you check? → inodes: `df -i`
11. Total size of a directory tree, human-readable? → `du -sh dir`12. Force a check every 40 mounts on `/dev/sda1`? → `tune2fs -c 40 /dev/sda1`
13. Convert ext2 to ext3? → `tune2fs -j /dev/sdX`
14. What must you do before running fsck on a filesystem? → unmount it
15. Repair ext4 using a backup superblock? → `e2fsck -b <block> /dev/sdX`
16. Mount `/dev/sdc1` on `/mnt/usb`, then detach it? → `mount /dev/sdc1 /mnt/usb` · `umount /mnt/usb`
17. Which file lists filesystems mounted at boot? Command to mount them all now? → `/etc/fstab` · `mount -a`
18. `-rwxr-xr--` in octal? → 754
19. Remove write permission from others on `file`? → `chmod o-w file`
20. Change owner and group of a directory tree to steve:devs? → `chown -R steve:devs dir`
21. What does SUID on `/usr/bin/passwd` achieve? → users run it with root's (the owner's) rights
22. Set the sticky bit on a shared directory? What does it do? → `chmod +t dir` (or `chmod 1777 dir`) · users can only delete their own files
23. Octal values of SUID, SGID and sticky? → 4 · 2 · 1 (in front: e.g. 4755)
24. umask 0022 – permissions of a new file and a new directory? → 644 · 755
25. Where do system configuration files live? Logs? New-user template files? → `/etc` · `/var/log` · `/etc/skel`
26. Why is `locate` faster than `find`, and what's the catch? → reads a database · misses files created since the last `updatedb`
27. Show a program's binary, man page and source locations? → `whereis prog`
28. How does the shell interpret `ls` (alias, built-in, file)? → `type ls`
29. Create a symbolic link `~/cp` to `/usr/bin/cp`? A hard link? → `ln -s /usr/bin/cp ~/cp` · `ln target link`
30. Symlink vs hard link – which shares an inode? Which can cross filesystems? → hard link shares the inode · symlink can cross filesystems
31. Hard vs soft quota limit? Default grace period? → hard = writes fail · soft = allowed for a grace period · 7 days
32. Enable quotas on all filesystems after setting fstab options? → `quotacheck -avmug` then `quotaon -av`
33. Edit user steve's quota? Edit the grace period? → `edquota -u steve` · `edquota -t`
34. ➕ `df` says the disk is 99% full but `du` adds up to much less – most likely cause, and how do you check? → a deleted file still held open by a process · `sudo lsof +L1`
35. ➕ What counts as a "mount" for `tune2fs -c`, and when does the triggered check run? → each boot-time or manual mount (not a remount) · fsck at the next boot, for fstab entries with pass 1 or 2
36. ➕ See a filesystem's current and maximum mount count? → `tune2fs -l /dev/sdX | grep -i 'mount count'`
