Here you go, Atul — a compact, SUSE-flavored Linux commands cheatsheet you can copy-paste into your notes. It covers SLES, openSUSE Leap, and Tumbleweed.

# SUSE Linux Commands Cheatsheet

## 🧭 System & OS Info

```bash
cat /etc/os-release            # Distro info
uname -a                       # Kernel
hostnamectl                    # Hostname + OS summary
uptime                         # Load/uptime
lsb_release -a                 # If lsb-release installed
```

## 🔑 Registration & Modules (SLES / Leap with SUSEConnect)

```bash
SUSEConnect --status-text
SUSEConnect --list-extensions
SUSEConnect -r <REGCODE> -e <email@example.com>     # Register
SUSEConnect -p <product>/<version>/<arch>           # Enable a module/add-on
# Example: SUSEConnect -p sle-module-web-scripting/15/x86_64
```

## 📦 Package Management (zypper)

```bash
sudo zypper refresh                                  # Refresh repos
sudo zypper refresh --gpg-auto-import-keys           # Auto-import keys
zypper repos (or zypper lr)                          # List repos
sudo zypper addrepo -cfp 90 <URL> <NAME>             # Add repo (cache,on,priority)
sudo zypper renamerepo <OLD> <NEW>                   # Rename
sudo zypper modifierepo -d <NAME>                    # Disable repo
sudo zypper removerepo <NAME>                        # Remove repo

zypper search <pattern>                              # Search
sudo zypper install <pkg1> <pkg2>                    # Install
sudo zypper install --from <REPO_ALIAS> <pkg>        # Force vendor/repo
sudo zypper remove <pkg>                             # Remove
zypper info <pkg>                                    # Package info
zypper se -i                                         # List installed packages

# Updates:
sudo zypper patch                                    # Apply patches (SLES/Leap)
sudo zypper update                                   # Update packages (Leap)
sudo zypper dist-upgrade                             # Tumbleweed recommended (dup)
# Tumbleweed best practice:
sudo zypper dup --no-allow-vendor-change

# Locks:
sudo zypper al <pkg>                                 # Add lock
sudo zypper rl <pkg>                                 # Remove lock

# Clean:
sudo zypper clean -a
```

### RPM (low-level)

```bash
rpm -qa | sort                                       # All installed
rpm -qi <pkg>                                        # Package info
rpm -ql <pkg>                                        # Files in package
rpm -qf /path/to/file                                # Which package owns file
sudo rpm -Uvh <file.rpm>                             # Install/upgrade local rpm
sudo rpm -e <pkg>                                    # Erase
```

## 🧰 YaST (text UI) & Modules

```bash
sudo yast                                            # TUI control center
sudo yast repositories                               # Manage repos
sudo yast users                                      # Users/groups
sudo yast lan                                        # Network
sudo yast firewall                                   # Firewall config
# GUI variant on desktops:
yast2
```

## 🖧 Networking

```bash
ip a                                                 # Addresses
ip r                                                 # Routes
ss -tulpn                                            # Listening sockets
ping -c3 <host>                                      # ICMP check
dig <name> +short                                    # DNS (install bind-utils)

# SUSE defaults: Wicked (servers) or NetworkManager (desktops)
sudo systemctl status wicked.service
sudo wicked show all                                 # Show wicked config
sudo wicked ifstatus <iface>
sudo wicked ifdown <iface> && sudo wicked ifup <iface>

# If NetworkManager is used:
nmcli device status
nmcli con show
sudo nmcli con add ...                               # Create connection
```

## 🔥 Firewall (firewalld on modern SLES/Leap)

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --add-service=http --permanent
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

## 🧩 Services & Boot

```bash
systemctl list-units --type=service
sudo systemctl enable --now <svc>                    # Enable + start
sudo systemctl disable --now <svc>                   # Disable + stop
systemctl status <svc>
journalctl -u <svc> -b                               # Logs for unit since boot
sudo systemctl set-default multi-user.target         # Headless default
sudo systemctl set-default graphical.target          # GUI default
```

## 📁 Filesystems, Btrfs & Snapper (SUSE default on root)

```bash
lsblk -f                                             # Block devices/FS
mount | column -t
df -hT                                               # Free space by FS type
sudo btrfs subvolume list /                          # Btrfs subvolumes
sudo snapper list                                    # Snapshots
sudo snapper create -d "pre-change"                  # Manual snapshot
sudo snapper diff <ID1> <ID2>                        # Show changes
# Rollback (reboot required; read docs carefully):
sudo snapper rollback <ID>
```

## 🪛 Transactional Systems (MicroOS / Server with Transactional-Update)

```bash
transactional-update                                 # Show help
sudo transactional-update pkg install <pkg>          # Install (then reboot)
sudo transactional-update dup                        # Update
sudo reboot
```

## 👤 Users & Groups

```bash
sudo useradd -m -s /bin/bash <user>
sudo passwd <user>
sudo usermod -aG wheel <user>                        # If 'wheel' sudoers exists
sudo groupadd <group>
id <user>
```

## 🔐 Security (AppArmor default on SUSE)

```bash
sudo aa-status                                       # Overall status
sudo aa-complain /usr/bin/<prog>                     # Put profile in complain
sudo aa-enforce  /usr/bin/<prog>                     # Enforce profile
sudo journalctl -t apparmor                          # AppArmor logs
```

## 📝 Logs & Troubleshooting

```bash
journalctl -xe                                       # Recent errors
journalctl -b                                        # Logs since last boot
journalctl -u <service>                              # Service logs
dmesg -T | less                                      # Kernel messages
sudo zypper ps                                       # Processes using deleted files
```

## ⏱️ Time & Locale

```bash
timedatectl                                          # Status
sudo timedatectl set-timezone Asia/Kolkata
localectl status
```

## ⚙️ Kernel & Modules

```bash
uname -r
lsmod
modinfo <module>
sudo modprobe <module>
zypper se -i kernel                                  # Installed kernel pkgs
```

## 📦 Patterns (task bundles)

```bash
zypper patterns                                      # List patterns
sudo zypper install -t pattern <pattern-name>        # Install a pattern
```

## 🧮 Processes & System Monitoring

```bash
ps aux --sort=-%mem | head
top                                                  # Or: sudo zypper in htop
free -h
vmstat 1 5
iostat -xz 1 5       # sudo zypper in sysstat
```

## 🌐 Open Ports & SELinux note

```bash
sudo ss -tulpn                                       # Open/listening sockets
# SUSE uses AppArmor by default, SELinux is typically disabled/not used.
```

## 🧹 Common Admin One-Liners

```bash
# Find large files under /var:
sudo find /var -xdev -type f -size +200M -printf '%p %s\n' 2>/dev/null | sort -nrk2 | head

# Who’s using disk in / (top directories):
sudo du -xh / --max-depth=1 2>/dev/null | sort -h

# Restore a missing /etc/resolv.conf (NetworkManager example):
sudo nmcli general reload && sudo systemctl restart NetworkManager
```

---

If you want, I can drop this into a neat printable PDF or a Markdown file for your repo (with sections for SLES vs Tumbleweed best practices).
