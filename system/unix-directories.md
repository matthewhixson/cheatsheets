# 🗂 Unix/Linux/macOS Directory Cheat Sheet

## Root Level (`/`)
The root of the filesystem. Everything starts here.

---

## 🔑 System & Configuration
| Directory  | Purpose |
|------------|---------|
| `/etc/`    | System-wide configuration files (text). Examples: `/etc/passwd`, `/etc/hosts`, `/etc/ssh/sshd_config`. |
| `/boot/`   | Boot loader files (Linux only) – kernel, initrd. |
| `/dev/`    | Device files (disks, terminals, etc). Example: `/dev/sda`, `/dev/null`. |
| `/lib/`, `/lib64/` | Shared libraries essential for system binaries. Like DLLs on Windows. |

---

## 👤 Users & Local Files
| Directory  | Purpose |
|------------|---------|
| `/home/` (Linux) | User directories (e.g. `/home/matt`). |
| `/Users/` (macOS) | macOS equivalent of `/home` (e.g. `/Users/matt`). |
| `/root/`   | Home directory for the root (superuser). |

---

## 📦 Applications & Binaries
| Directory  | Purpose |
|------------|---------|
| `/bin/`    | Essential binaries for all users (`ls`, `cat`, `cp`). |
| `/sbin/`   | Essential binaries for system administration (`mount`, `shutdown`). |
| `/usr/`    | Unix System Resources – apps and files not needed to boot but required for normal use. |
| `/usr/bin/` | Most user commands (e.g. `git`, `python`). |
| `/usr/sbin/` | Non-essential admin commands. |
| `/usr/lib/` | Libraries for `/usr/bin`. |
| `/usr/local/` | Locally compiled/installed software (not managed by OS package manager). |

---

## 🔄 Variable Data
| Directory  | Purpose |
|------------|---------|
| `/var/`    | Variable data that changes frequently. |
| `/var/log/` | System/application logs. |
| `/var/tmp/` | Temporary files that survive reboots. |
| `/var/spool/` | Queued tasks (mail, print jobs). |
| `/tmp/`    | Temporary files (usually wiped on reboot). |

---

## 📡 Network & Optional
| Directory  | Purpose |
|------------|---------|
| `/opt/`    | Optional add-on software (often large 3rd-party apps, e.g. `/opt/google/chrome`). |
| `/mnt/`    | Temporary mount point for filesystems. |
| `/media/`  | Mount points for removable media (USB, CDs, external drives). |
| `/srv/`    | Data served by the system (web, FTP, etc). |

---

## 🍏 macOS Specific
| Directory  | Purpose |
|------------|---------|
| `/System/` | Core OS files and libraries. |
| `/Applications/` | System-wide graphical apps. |
| `/Library/` | System-wide app support/config files. |
| `~/Library/` | Per-user app support/config files. |

---

## 🚀 Quick Memory Hooks
- **`/etc`** → “Editable Text Configs”  
- **`/bin`** → “Basic binaries”  
- **`/sbin`** → “System binaries”  
- **`/usr/local`** → “User-installed stuff”  
- **`/var`** → “Variable data (logs, spools, temp)”  
- **`/opt`** → “Optional packages”  
- **`/dev`** → “Devices”  

