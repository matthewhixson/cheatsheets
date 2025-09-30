# 🖥️ Bash Commands Cheat Sheet

Quick reference for common Bash commands and shortcuts.

---

## 🔧 File & Directory Management
| Command | Description |
|---------|-------------|
| `pwd` | Print working directory. |
| `ls` | List files. |
| `ls -l` | Long listing (permissions, owner, size, date). |
| `ls -a` | Show hidden files. |
| `cd DIR` | Change directory. |
| `cd ..` | Go up one level. |
| `cd -` | Go back to previous directory. |
| `mkdir DIR` | Create directory. |
| `rmdir DIR` | Remove empty directory. |
| `rm -r DIR` | Remove directory and contents recursively. |
| `touch FILE` | Create empty file or update timestamp. |
| `cp SRC DEST` | Copy file. |
| `cp -r SRC DEST` | Copy directory recursively. |
| `mv SRC DEST` | Move or rename file/directory. |
| `rm FILE` | Delete file. |

---

## 📄 Viewing & Editing Files
| Command | Description |
|---------|-------------|
| `cat FILE` | Print file contents. |
| `less FILE` | View file with paging. |
| `head FILE` | First 10 lines of file. |
| `head -n 20 FILE` | First 20 lines. |
| `tail FILE` | Last 10 lines. |
| `tail -f FILE` | Stream file updates (e.g. logs). |
| `nano FILE` | Simple text editor. |
| `vim FILE` | Advanced text editor. |

---

## 🔍 Searching
| Command | Description |
|---------|-------------|
| `grep PATTERN FILE` | Search for pattern in file. |
| `grep -r PATTERN DIR` | Recursive search in directory. |
| `grep -i PATTERN FILE` | Case-insensitive search. |
| `find DIR -name "*.txt"` | Find files by name. |
| `find DIR -type d` | Find directories. |

---

## ⚙️ Process Management
| Command | Description |
|---------|-------------|
| `ps` | Show processes. |
| `ps aux` | Detailed process list. |
| `top` | Live process monitor. |
| `htop` | Enhanced process monitor (if installed). |
| `kill PID` | Kill process by ID. |
| `kill -9 PID` | Force kill process. |
| `jobs` | Show background jobs. |
| `fg %1` | Bring job 1 to foreground. |
| `bg %1` | Resume job 1 in background. |

---

## 🌐 Networking
| Command | Description |
|---------|-------------|
| `ping HOST` | Test network connectivity. |
| `curl URL` | Fetch a URL. |
| `wget URL` | Download file (if installed). |
| `ssh user@host` | Connect to remote system. |
| `scp SRC DEST` | Copy files over SSH. |
| `netstat -tulnp` | List listening ports (Linux). |
| `ss -tulnp` | Modern alternative to netstat. |

---

## 📦 Permissions
| Command | Description |
|---------|-------------|
| `chmod 644 FILE` | Set read/write owner, read others. |
| `chmod +x FILE` | Make file executable. |
| `chown USER:GROUP FILE` | Change owner and group. |
| `sudo COMMAND` | Run command as superuser. |

---

## 📂 Archives & Compression
| Command | Description |
|---------|-------------|
| `tar -cvf archive.tar files/` | Create tar archive. |
| `tar -xvf archive.tar` | Extract tar archive. |
| `tar -czvf archive.tar.gz files/` | Create compressed tarball. |
| `tar -xzvf archive.tar.gz` | Extract compressed tarball. |
| `zip archive.zip file1 file2` | Create zip archive. |
| `unzip archive.zip` | Extract zip archive. |

---

## ⏱ History & Shortcuts
| Command | Description |
|---------|-------------|
| `history` | Show command history. |
| `!!` | Run last command again. |
| `!n` | Run command number `n` from history. |
| `!string` | Run last command starting with `string`. |
| `Ctrl + C` | Kill current command. |
| `Ctrl + Z` | Suspend current command. |
| `Ctrl + D` | Exit shell. |
| `Tab` | Auto-complete command/file. |

---

## 🧑‍💻 Useful Tips
- Chain commands: `cmd1 && cmd2` (run 2 if 1 succeeds).  
- Run regardless: `cmd1 ; cmd2`.  
- Run in background: `cmd &`.  
- Redirect output: `>` (overwrite), `>>` (append).  
- Redirect errors: `2> file`, or combine: `&> file`.  
- Pipe: `cmd1 | cmd2`.  

---

