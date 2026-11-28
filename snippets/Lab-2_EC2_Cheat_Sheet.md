# Lab 2 – EC2 Cheat Sheet

Take-away snippets from *Creating an Amazon EC2 Instance*, plus the troubleshooting from working through it. Lab region: **US West (Oregon) – `us-west-2`**.

---

## 1. Launching an instance (console wizard)

**EC2 → Launch instance**. The settings that matter:

| Setting | Lab value | Why it matters |
|---|---|---|
| **Name** | optional | Creates a tag `Name=<value>`. Tag real resources (Key/Value pairs) to stay organised |
| **AMI** | Amazon Linux | Amazon Machine Image = the blueprint / "DNA" of the instance (OS + preinstalled software) |
| **Instance type** | `t3.micro` | Family + vCPUs + memory + price. `t3` = **burstable**: runs on CPU credits |
| **Key pair** | `lab-key-pair` (new) | Downloads the **private** key (`.pem`) once – AWS keeps no copy |
| **Network** | Allow SSH from `0.0.0.0/0` | Security group opens **port 22** to the whole internet – OK for a lab, bad practice for real |
| **Storage** | 8 GiB **gp3** root volume | The system disk (EBS) |
| **Advanced → Credit specification** | **Standard** ⚠ | *Unlimited* lets a t3 burst and bill extra – the lab bans you for it |

- `0.0.0.0/0` = any IPv4 address. **My IP** = only your current IP. Better, but it breaks when your IP changes, and it blocks EC2 Instance Connect (section 3).
- Real deployments use the API / SDKs / **CloudFormation** / **Terraform**, where public SSH is **off** unless you opt in.

**Instance states:** `Pending` → `Running` (~30 s) → `Stopping`/`Stopped` or `Shutting-down` → `Terminated`

- A **public IPv4 address** is assigned at start and **changes on every stop/start**. Always re-check it in the **Details** tab.

**Default usernames by AMI:**

| AMI | User |
|---|---|
| Amazon Linux / RHEL | `ec2-user` |
| Ubuntu | `ubuntu` |
| Debian | `admin` |

---

## 2. Key pairs, PEM and PPK

A key pair = **two halves**:

| Half | Lives | Notes |
|---|---|---|
| **Private key** (`lab-key-pair.pem`) | **Only on your machine** | Anyone with it can log in. Lose it → you can't download it again |
| **Public key** | **On the instance** – `~ec2-user/.ssh/authorized_keys`, written at first boot | Safe to share |

**PEM vs PPK** – the **same private key**, different file formats:

| | PEM (`.pem`) | PPK (`.ppk`) |
|---|---|---|
| Used by | OpenSSH (`ssh` on Linux, macOS, **Windows 10 1803+/11**), OpenSSL, **AWS** | **PuTTY**, PuTTYgen, WinSCP, Pageant |
| Looks like | `-----BEGIN RSA PRIVATE KEY-----` … base64 … | `PuTTY-User-Key-File-3: ssh-rsa` + public key + `Private-MAC` integrity check |

- **PuTTYgen converts:** *Load* the `.pem` (set the file filter to *All Files*) → *Save private key* → `.ppk`. Back again: *Conversions → Export OpenSSH key*.
- **Do you need PuTTY?** Only on old Windows (pre-April 2018) or locked-down machines. Modern Windows has OpenSSH built in:

```powershell
ssh -V                        # e.g. OpenSSH_for_Windows_9.5p1 → no PuTTY needed
```

### Lock the private key down (`ssh` refuses "UNPROTECTED PRIVATE KEY FILE")

Linux / macOS:

```bash
chmod 400 lab-key-pair.pem    # owner read-only
```

Windows PowerShell (no `chmod` – use `icacls` to set ACLs):

```powershell
icacls .\lab-key-pair.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"
icacls .\lab-key-pair.pem     # check: only your account, (R)
```

- `/inheritance:r` drops the permissions inherited from the folder. `/grant:r` sets **you, read-only**.
- Still other accounts listed? `icacls .\lab-key-pair.pem /remove "BUILTIN\Users" "NT AUTHORITY\Authenticated Users" "Everyone"`

### ⚠ Keep keys out of git

Best: store them in `~/.ssh/` (`$HOME\.ssh\` on Windows), outside any repo. Otherwise, in the repo root:

```powershell
Add-Content .gitignore "`n*.pem`n*.ppk`n**/Junk-KeyMat/"
```

---

## 3. Three ways to connect

| Method | Where it runs | Key used | Needs |
|---|---|---|---|
| **EC2 Instance Connect** | Browser (Connect button) | **None of yours** – AWS pushes a temporary key, valid 60 s | Port 22 open to AWS's service range |
| **OpenSSH `ssh`** | Your terminal (Linux / macOS / PowerShell) | Your `.pem` | Port 22 open to **your** IP |
| **PuTTY** | Windows GUI | Your `.ppk` | Port 22 open to your IP |

### EC2 Instance Connect
**Instances → right-click instance → Connect → EC2 Instance Connect** → username `ec2-user` (**no trailing space!**) → **Connect**.

- The connection comes from **AWS's servers**, not your PC. For Oregon that's `18.237.140.160/29`. A security group set to *My IP* only will therefore block it.

### OpenSSH

```bash
ssh -i lab-key-pair.pem ec2-user@<public-ip>
```

Tip: **Instances → Connect → SSH client** tab generates this command for you.

### PuTTY
**Session → Host Name** = public IP → **Connection > SSH > Auth > Credentials → Private key file** = your `.ppk` → **Open** → log in as `ec2-user`.

---

## 4. Troubleshooting a failed connection

| Symptom | Meaning | Check |
|---|---|---|
| `Connection timed out` | Packets silently dropped – the key was **never even tried** | Instance running? Right IP? Security group? Your network blocking 22? |
| Instance Connect: *Error establishing an SSH connection* | AWS's servers can't reach port 22 | Security group allows `0.0.0.0/0` or `18.237.140.160/29`; status checks 2/2; username exact |
| `Permission denied (publickey)` | Reached the box, key/user rejected | Right `.pem` for this instance? Right username for the AMI? |
| `UNPROTECTED PRIVATE KEY FILE` | Key file readable by others | `chmod 400` / `icacls` (section 2) |

**Check in the console (in this order):**
1. **Instances → select → Details**: state **Running**, status checks **2/2**, note the current **Public IPv4 address**.
2. **Security** tab → **Inbound rules**: need **SSH / TCP / 22** from `0.0.0.0/0` (or your IP + `18.237.140.160/29`).
3. Fix: click the **sg-…** link → **Edit inbound rules** → **Add rule** → Type **SSH**, Source **Anywhere-IPv4** → **Save rules** (applies instantly, no reboot).

**Is it AWS or my network?** (PowerShell):

```powershell
Test-NetConnection <public-ip> -Port 22     # your instance
Test-NetConnection github.com -Port 22      # known-good SSH host
```

- GitHub OK, instance fails → **AWS side** (state, IP, security group).
- Both fail → **your network** blocks outbound 22 (corporate / hotel Wi-Fi). Try a phone hotspot.

---

## 5. Instance metadata (IMDS) – run *on* the instance

`169.254.169.254` = special link-local address that only answers from inside an EC2 instance. **IMDSv2** requires a session token first.

Get a token (valid 1 hour), stored in a Bash variable:

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 3600")
```

List all categories:

```bash
curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/
```

Then append a path:

| Path (after `/latest/meta-data/`) | Returns |
|---|---|
| `instance-id` | e.g. `i-0c3d79d9bae8f9d38` |
| `instance-type` | `t3.micro` |
| `ami-id` | AMI the instance was launched from |
| `hostname` | Internal DNS hostname |
| `public-ipv4` · `local-ipv4` | Public / private IP |
| `security-groups` | Attached security group names |
| `placement/region` | e.g. `us-west-2` |
| `public-keys/0/openssh-key` | The **public** half of your key pair |
| `iam/` | Attached IAM role (if any) |

```bash
curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-type
```

- `-w "\n"` = print a newline after the output · `-H` = send the token header · `-v` = verbose (shows the HTTP request/response)
- `\` at a line end = continue the command on the next line.
- Metadata is **what the instance is** (static config) – **no performance data** (CPU, memory, disk). Useful for automating instance setup.

---

## 6. CPU utilisation over the last N minutes

**From AWS – CloudWatch** (measured by the hypervisor, no setup):
- Console: **Instances → select → Monitoring** tab → *CPU utilization (%)*.
- Basic monitoring = **one point per 5 min** (detailed monitoring = 1 min, extra cost).
- On a `t3`, also watch **CPUCreditBalance** – when it hits 0 the instance is throttled.

**From inside the instance** (see the observability tool reference):

```bash
uptime                 # load average over 1 / 5 / 15 min (run-queue, not CPU %)
```

```bash
vmstat 60 10           # live: 10 one-minute samples (ignore the first since-boot line)
```

```bash
sudo dnf install -y sysstat && sudo systemctl enable --now sysstat
sar -u                 # CPU history – only from when collection started
```

- Inside a VM, watch **`st` (steal)**: CPU time the hypervisor gave to others. High steal on a t3 = out of credits.

---

## 7. Stop vs terminate

| | **Stop** | **Terminate** |
|---|---|---|
| Instance | Can start again later | **Gone for good** |
| Root volume data | Kept | **Deleted** (by default) |
| Public IP | Released – new one on start | Released |
| Billing | Compute stops (storage still billed) | Stops |

**Instances → select → Instance state → Terminate (delete) instance → Terminate (delete)**. State goes `Running` → `Shutting-down` → `Terminated`. EC2 bills **per second** in most cases.

---

## 8. PowerShell odds and ends

```powershell
cd -                   # back to the previous directory (PowerShell 7+; cd + goes forward)
```

```powershell
pushd C:\other\dir     # Windows PowerShell 5.1: go there, remembering where you were…
popd                   # …and jump back
```

```powershell
$PSVersionTable.PSVersion    # which PowerShell am I running?
```

---

## Quick reference

| Task | Command / location |
|---|---|
| Connect (OpenSSH) | `ssh -i lab-key-pair.pem ec2-user@<ip>` |
| Protect key | `chmod 400 key.pem` · Windows: `icacls key.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"` |
| PEM → PPK | PuTTYgen: Load (All Files) → Save private key |
| Instance Connect needs | Port 22 from `18.237.140.160/29` (Oregon) or `0.0.0.0/0` |
| Check SSH rule | Instance → **Security** tab → Inbound rules |
| Test port 22 | `Test-NetConnection <ip> -Port 22` |
| Metadata token | `TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 3600")` |
| Metadata query | `curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/<path>` |
| CPU history | Console **Monitoring** tab (CloudWatch) · inside: `uptime`, `vmstat`, `sar -u` |
| Clean up | Instance state → **Terminate** (permanent) vs **Stop** (resumable, IP changes) |
