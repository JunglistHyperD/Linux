# Linux Disk & Filesystem – Preventive Maintenance Cheat Sheet

Companion to the *Partitions and Filesystems Cheat Sheet*. Commands that **stop problems before they happen**, grouped by what they protect.

> 📘 = covered in the course / exam. Everything else is real-world admin practice.
>
> **The idea:** monitoring gives you **warning** → consistency checks catch damage **early** → space controls prevent **outages** → backups and snapshots **save you** when everything else fails.

---

## 1. Disk hardware health – catch a dying drive early

Install the SMART tools first: `sudo apt install smartmontools` (`dnf` on Fedora/RHEL).

Quick health verdict from the drive's own self-monitoring (PASSED / FAILED):

```bash
sudo smartctl -H /dev/sda
```

Full SMART data:

```bash
sudo smartctl -a /dev/sda
```

- Watch **Reallocated_Sector_Ct**, **Current_Pending_Sector** and **UDMA_CRC_Error_Count** – rising numbers = plan a replacement.

Run the drive's built-in self-test, then read the result later with `-a`:

```bash
sudo smartctl -t short /dev/sda      # a few minutes
sudo smartctl -t long /dev/sda       # thorough – can take hours
```

Monitor SMART continuously, with warnings logged / emailed:

```bash
sudo systemctl enable --now smartd
```

Scan a suspect disk for unreadable sectors (read-only, slow):

```bash
sudo badblocks -sv /dev/sdc
```

Spot kernel-reported disk errors before they turn into corruption:

```bash
sudo dmesg | grep -iE 'I/O error|ata|nvme'
```

| Command | Helps with |
|---|---|
| `smartctl -H` | Quick pass/fail health |
| `smartctl -a` | Full attributes – early warning signs |
| `smartctl -t short` / `-t long` | Drive self-tests |
| `smartd` | Continuous monitoring + alerts |
| `badblocks -sv` | Find bad sectors |
| `dmesg \| grep` | Kernel I/O errors |

⚠ SMART usually isn't available inside VMs or on cloud volumes (EBS) – the hypervisor / provider handles hardware health there.

---

## 2. Filesystem consistency – find problems before they spread

📘 Scheduled fsck every 40 mounts or monthly (ext2/3/4):

```bash
sudo tune2fs -c 40 -i 1m /dev/sda1
```

**Read-only** check – reports problems, changes nothing (unmount first for a reliable result):

```bash
sudo e2fsck -n /dev/sdc1             # ext2/3/4
sudo xfs_repair -n /dev/sdc1         # XFS equivalent
```

Btrfs: read every block and verify checksums **online**, repairing from a good copy where it can:

```bash
sudo btrfs scrub start /mnt/data
sudo btrfs scrub status /mnt/data
```

ext4 **online** check without unmounting (needs LVM with free snapshot space):

```bash
sudo e2scrub /dev/vg/lv
```

📘 On an error, remount **read-only** instead of carrying on and making the damage worse:

```bash
sudo tune2fs -e remount-ro /dev/sda1
```

…or as an fstab option: `errors=remount-ro` (Ubuntu sets this on `/` by default).

| Command | Helps with |
|---|---|
| 📘 `tune2fs -c` / `-i` | Scheduled checks at boot |
| `e2fsck -n` · `xfs_repair -n` | Safe dry-run health check |
| `btrfs scrub` | Online checksum verification + self-repair |
| `e2scrub` | Online ext4 check (LVM) |
| 📘 `tune2fs -e remount-ro` | Contain damage on error |

---

## 3. Space – full disks cause outages and corruption

📘 Free space and free inodes per filesystem:

```bash
df -h
df -i
```

📘 Find what's growing before it fills the disk:

```bash
sudo du -sh /var/* | sort -h
```

📘 Quotas – stop one user or group filling a shared filesystem:

```bash
sudo repquota -a
sudo edquota -u steve
```

Change the share **reserved for root** (default 5%) – keep some on `/` so root can still log in and clean up; lower it on big data-only disks:

```bash
sudo tune2fs -m 1 /dev/sdb1
```

**Log rotation** – compress and delete old logs automatically (config in `/etc/logrotate.conf` + `/etc/logrotate.d/`):

```bash
sudo logrotate -d /etc/logrotate.conf     # -d = dry run: show what would happen
```

Cap the **systemd journal**:

```bash
sudo journalctl --disk-usage
sudo journalctl --vacuum-size=500M
```

…permanently: `SystemMaxUse=500M` in `/etc/systemd/journald.conf`.

Remove **old kernels and unused packages**, clear the package cache:

```bash
sudo apt autoremove && sudo apt clean     # Debian / Ubuntu
sudo dnf autoremove && sudo dnf clean all # Fedora / RHEL
```

| Command | Helps with |
|---|---|
| 📘 `df -h` · `df -i` | Watch space + inodes |
| 📘 `du -sh … \| sort -h` | Find the space hog |
| 📘 `edquota` · `repquota` | Per-user / group limits |
| `tune2fs -m` | Root's emergency reserve |
| `logrotate` | Stop logs growing forever |
| `journalctl --vacuum-size` | Cap the journal |
| `apt autoremove` · `apt clean` | Old kernels + package cache |

---

## 4. SSD care

Tell the SSD which blocks are free (**TRIM**) – keeps it fast and spreads wear:

```bash
sudo fstrim -av
```

Run it automatically every week (on by default on Ubuntu):

```bash
sudo systemctl enable --now fstrim.timer
systemctl list-timers fstrim.timer
```

fstab option **`noatime`** – stops a write on every file *read* (access-time updates): less wear, slightly faster.

```text
UUID=…   /data   ext4   defaults,noatime   0   2
```

| Command | Helps with |
|---|---|
| `fstrim -av` | TRIM free blocks now |
| `fstrim.timer` | Weekly TRIM |
| `noatime` | Fewer writes |

---

## 5. Redundancy and backups – the real prevention

Software RAID health – spot a failed / degraded member before a second one goes:

```bash
cat /proc/mdstat                 # [UU] = healthy · [U_] = a member has failed
sudo mdadm --detail /dev/md0
```

📘 Archive backup (course 4):

```bash
sudo tar -czvf backup-$(date +%F).tar.gz /etc /home
```

Efficient **incremental** backup – copies only what changed:

```bash
rsync -a --delete /data/ /backup/data/
```

📘 Whole-disk **image** before risky work (course 4) – check device names with `lsblk` first:

```bash
sudo dd if=/dev/sda of=/mnt/backup/sda.img bs=4M status=progress
```

**LVM snapshot** – instant point-in-time copy before an upgrade or migration:

```bash
sudo lvcreate -s -L 5G -n data_snap /dev/vg/data
```

**AWS** – EBS snapshots (console: *EC2 → Volumes → Actions → Create snapshot*, or schedule them with **Data Lifecycle Manager** / **AWS Backup**):

```bash
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 --description "pre-upgrade"
```

| Command | Helps with |
|---|---|
| `/proc/mdstat` · `mdadm --detail` | RAID health |
| 📘 `tar -czvf` | File-level backups |
| `rsync -a` | Fast incremental backups |
| 📘 `dd` | Whole-disk images |
| `lvcreate -s` | Instant snapshots |
| EBS snapshots | Cloud volume backups |

⚠ A backup you've never restored is a hope, not a backup – **test restores** regularly.

---

## 6. Boot safety – a bad mount mustn't stop the machine

| Setting / command | Helps with |
|---|---|
| fstab **`nofail`** | A missing data disk (e.g. a detached EBS volume) doesn't hang the boot |
| fstab **`UUID=`** instead of `/dev/sdb1` | Device names can change between boots; UUIDs don't – the wrong disk never lands on the wrong mount point |
| 📘 fstab **pass** field (`1` root, `2` others, `0` never) | Controls which filesystems fsck checks at boot, and in what order |

Get UUIDs:

```bash
sudo blkid
```

**Test fstab after editing, before you reboot** – a typo can stop the machine booting:

```bash
sudo mount -a
sudo findmnt --verify
```

---

## 7. A simple routine

| How often | Do |
|---|---|
| **Daily** (automate / alert) | `df -h` + `df -i` thresholds · `smartd` alerts · backups run · `dmesg` errors |
| **Weekly** | `fstrim` (timer) · check `/proc/mdstat` · glance at `du` on `/var` |
| **Monthly** | `smartctl -t long` · test-restore a backup · `apt autoremove` · review quotas (`repquota -a`) |
| **Before risky work** | Snapshot (LVM / EBS) or `dd` image · `e2fsck -n` dry run |
| **After editing fstab** | `mount -a` + `findmnt --verify` – before rebooting |

---

## Quick reference

| Protects | Key commands |
|---|---|
| Hardware | `smartctl -H` / `-a` / `-t short` · `smartd` · `badblocks -sv` · `dmesg \| grep -i error` |
| Consistency | 📘 `tune2fs -c 40 -i 1m` · `e2fsck -n` · `xfs_repair -n` · `btrfs scrub` · `e2scrub` · 📘 `tune2fs -e remount-ro` |
| Space | 📘 `df -h` · `df -i` · `du -sh` · `edquota` / `repquota` · `tune2fs -m` · `logrotate` · `journalctl --vacuum-size` · `apt autoremove` |
| SSD | `fstrim -av` · `fstrim.timer` · `noatime` |
| Backups | `/proc/mdstat` · `mdadm --detail` · 📘 `tar` · `rsync -a` · 📘 `dd` · `lvcreate -s` · EBS snapshots |
| Boot | fstab `nofail` · `UUID=` · pass field · `blkid` · `mount -a` · `findmnt --verify` |
