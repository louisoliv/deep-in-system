# DEEP IN SYSTEM

This will serve as a guide with commands and comments for system administration setup.

---

## TABLE OF CONTENTS

1. [Virtual Machine Setup](#1-virtual-machine-setup)
2. [Network Configuration](#2-network-configuration)
3. [Security Configuration](#3-security-configuration)
4. [User Management](#4-user-management)
5. [Services Configuration](#5-services-configuration)
6. [Database Setup](#6-database-setup)
7. [WordPress Installation](#7-wordpress-installation)
8. [Backup Configuration](#8-backup-configuration)
9. [Export and Submission](#9-export-and-submission)
10. [Audit Checklist](#10-audit-checklist)

---

## 1. VIRTUAL MACHINE SETUP

### 1.1 Install VirtualBox (Ubuntu 22.04 Host)

Website: https://www.virtualbox.org/wiki/Linux_Downloads
```bash
sudo apt install ./virtualbox-7.2_7.2.4-170995~Ubuntu~jammy_amd64.deb
```

If permission issues:
```bash
chmod 644 ~/Téléchargements/virtualbox-7.2_7.2.4-170995~Ubuntu~jammy_amd64.deb
```

Check version:
```bash
VBoxManage --version
# Expected: 7.2.4r170995
```

Launch VirtualBox:
```bash
virtualbox
```

### 1.2 Download Ubuntu Server LTS

Website: https://ubuntu.com/download/server

Download: **Ubuntu 24.04 LTS** (latest LTS)

### 1.3 VM Configuration

**Disk partitions (30GB total):**
- swap: 4GB
- /: 15GB
- /home: 5GB
- /backup: 6GB

**Network:**
- Adapter 1: NAT (for Internet access)
- Port forwarding configured in VirtualBox

**Hostname format:** `{username}-host`

After installation complete:
1. Click "Reboot now"
2. Log in with your credentials
3. System ready!

---

## 2. NETWORK CONFIGURATION

### 2.1 Configure Static IP Address

**Important:** VM must be in NAT mode for Internet access.

1. Check current IP address:
```bash
ip addr
# Look for enp0s3 interface
# Example: 10.0.2.15/24
```

2. Edit Netplan configuration:
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

If permission issues:
```bash
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo chown root:root /etc/netplan/00-installer-config.yaml
```

3. Configure static IP:
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 10.0.2.15/24
      routes:
        - to: default
          via: 10.0.2.2
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

**⚠️ Important:** No tabs, only spaces for indentation!

4. Generate and apply configuration:
```bash
sudo netplan generate
sudo netplan apply
```

5. Verify new IP:
```bash
ip addr
```

6. Test connectivity:
```bash
ping -c 5 google.com
# Expected: 0% packet loss
```

### 2.2 Disable cloud-init network configuration

Create disable file:
```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

Add this line:
```
network: {config: disabled}
```

Apply:
```bash
sudo netplan apply
```

### 2.3 Verify no dynamic IP
```bash
ip a | grep dynamic
# Expected: Only IPv6 dynamic (normal for SLAAC auto-config)
```

IPv4 verification:
```bash
ip -4 a
# Expected: Static IP without "dynamic" keyword
```

---

## 3. SECURITY CONFIGURATION

### 3.1 SSH Configuration

Edit SSH config:
```bash
sudo nano /etc/ssh/sshd_config
```

Required settings:
```
Port 2222
PermitRootLogin no
PubkeyAuthentication yes
```

Restart SSH service:
```bash
sudo systemctl restart sshd
```

### 3.2 Firewall Setup
```bash
# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow required ports
sudo ufw allow 2222/tcp    # SSH
sudo ufw allow 80/tcp      # HTTP (WordPress)
sudo ufw allow 8080/tcp    # Alternative HTTP port
sudo ufw allow 21/tcp      # FTP control
sudo ufw allow 20/tcp      # FTP data
sudo ufw allow 40000:40100/tcp  # FTP passive mode

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

**🎯 Port justifications for audit:**
- 2222 → Secure remote administration (SSH)
- 80/8080 → WordPress website
- 21/20 → FTP file transfer
- 40000-40100 → FTP passive mode

**⚠️ MySQL port 3306 must NOT be open!**

---

## 4. USER MANAGEMENT

### 4.1 Main User

**Username:** Your login (must be sudoer)
```bash
# Verify
whoami
groups
# Should include "sudo" group
```

### 4.2 User: luffy

**Configuration:**
- Authentication: SSH key-based (public key)
- Home directory: `/home/luffy`
- Sudoer: YES

**Create user:**
```bash
sudo useradd -m -s /bin/bash luffy
sudo usermod -aG sudo luffy
```

**Configure SSH key:**

1. Generate key on host PC:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/luffy_ed25519
```

2. Copy public key to VM:
```bash
# In VM:
sudo mkdir -p /home/luffy/.ssh
sudo nano /home/luffy/.ssh/authorized_keys
# Paste the COMPLETE public key including:
# ssh-ed25519 AAAA...key-content... luffy@hostname
```

3. Set permissions:
```bash
sudo chmod 700 /home/luffy/.ssh
sudo chmod 600 /home/luffy/.ssh/authorized_keys
sudo chown -R luffy:luffy /home/luffy/.ssh
```

4. Test connection from host PC:
```bash
ssh -i ~/.ssh/luffy_ed25519 luffy@127.0.0.1 -p 2222
# Should connect WITHOUT password
```

**⚠️ CRITICAL:** The authorized_keys file must contain:
```
ssh-ed25519 AAAA[long-key-content] luffy@hostname
```
Complete format including the algorithm prefix and username suffix!

### 4.3 User: zoro

**Configuration:**
- Authentication: Password
- Home directory: `/home/zoro`
- Sudoer: NO

**Create user:**
```bash
sudo useradd -m -s /bin/bash zoro
sudo passwd zoro
# Enter custom password (note it for audit!)
```

**Verify:**
```bash
# Check groups (should NOT include sudo)
groups zoro
# Expected: zoro : zoro

# Test sudo access
ssh zoro@127.0.0.1 -p 2222
sudo whoami
# Expected: "zoro is not in the sudoers file"
```

### 4.4 User: nami

**Configuration:**
- Purpose: FTP access to /backup
- Access: Read-only
- Authentication: Password

**Create user:**
```bash
sudo useradd -m -s /bin/bash nami
sudo passwd nami
# Enter custom password (note it for audit!)
```

---

## 5. SERVICES CONFIGURATION

### 5.1 FTP Server (vsftpd)

**Install:**
```bash
sudo apt update
sudo apt install vsftpd -y
```

**Configure:**
```bash
sudo nano /etc/vsftpd.conf
```

Required settings:
```conf
anonymous_enable=NO
local_enable=YES
write_enable=NO
chroot_local_user=YES
allow_writeable_chroot=YES
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
xferlog_enable=YES
xferlog_file=/var/log/vsftpd.log
user_config_dir=/etc/vsftpd/user_conf
```

**Configure nami user:**
```bash
sudo mkdir -p /etc/vsftpd/user_conf
sudo nano /etc/vsftpd/user_conf/nami
```

Content:
```conf
local_root=/backup
write_enable=NO
```

**Set permissions:**
```bash
sudo chmod 755 /backup
sudo chmod 644 /backup/*.tar.gz
```

**Restart service:**
```bash
sudo systemctl restart vsftpd
sudo systemctl enable vsftpd
```

**Test FTP:**
```bash
ftp localhost
# Login: nami
# Password: [your-password]
# Commands: ls, get <file>, quit
```

### 5.2 FTP Client (for testing)

On host PC:
```bash
sudo apt install ftp
ftp 127.0.0.1 2121
```

---

## 6. DATABASE SETUP

### 6.1 Pre-installation Checks

**MANDATORY:** Verify all before installing!

1. Check firewall (port 3306 must NOT be open):
```bash
sudo ufw status verbose | grep 3306
# Expected: No result
```

2. Check MySQL not installed:
```bash
mysql --version
# Expected: command not found
```

3. Check port 3306 not listening:
```bash
sudo ss -tlnp | grep 3306
# Expected: No result
```

4. Verify working as non-root:
```bash
whoami
# Expected: Your username (NOT root)
```

5. Check local IP:
```bash
hostname -I
# Expected: Your static IP
```

### 6.2 Install MySQL Server

**⚠️ CRITICAL:** VM must be in NAT mode for Internet access!
```bash
sudo apt update
sudo apt install mysql-server
```

**Check installation:**
```bash
sudo systemctl status mysql
# Expected: Active: active (running)
```

**Test connection:**
```bash
sudo mysql
# Expected: mysql> prompt
```

### 6.3 MySQL Security Configuration

**Configure bind address:**
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Verify line:
```
bind-address = 127.0.0.1
```

**Verify root access (localhost only):**
```bash
sudo mysql
```

In MySQL:
```sql
SELECT user, host FROM mysql.user WHERE user='root';
-- Expected: root | localhost
EXIT;
```

**Verify MySQL listening locally only:**
```bash
sudo netstat -tlnp | grep mysql
# Expected: 127.0.0.1:3306 (NOT 0.0.0.0:3306)
```

### 6.4 Create WordPress Database and User
```bash
sudo mysql
```

In MySQL:
```sql
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
GRANT PROCESS, LOCK TABLES ON *.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**Create MySQL config file for backups:**
```bash
sudo nano /root/.my.cnf
```

Content:
```
[client]
user=wpuser
password=your_secure_password
```

Secure the file:
```bash
sudo chmod 600 /root/.my.cnf
```

---

## 7. WORDPRESS INSTALLATION

### 7.1 Install Apache and PHP
```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php php-mysql -y
```

**Enable PHP module:**
```bash
sudo a2enmod php8.3
sudo systemctl restart apache2
```

### 7.2 Download and Install WordPress
```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo mv wordpress/* /var/www/html/
sudo rm /var/www/html/index.html
```

**Set permissions:**
```bash
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

### 7.3 Configure Apache

**Set DirectoryIndex:**
```bash
sudo nano /etc/apache2/mods-enabled/dir.conf
```

Ensure index.php is first:
```
DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
```

**Add ServerName:**
```bash
echo "ServerName localhost" | sudo tee -a /etc/apache2/apache2.conf
```

**Restart Apache:**
```bash
sudo systemctl restart apache2
```

### 7.4 Configure WordPress

**Access in browser (from host PC):**
```
http://127.0.0.1:8080/
```

**Follow installation wizard:**
- Database name: wordpress
- Username: wpuser
- Password: [your-password]
- Database host: localhost

**Complete setup:**
- Site title: Your choice
- Admin username: Your choice
- Admin password: Secure password
- Email: Your email

### 7.5 Protect wp-config.php
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Add before `</VirtualHost>`:
```apache
<Files wp-config.php>
    Require all denied
</Files>
```

Restart Apache:
```bash
sudo systemctl restart apache2
```

**Test protection:**
```
http://127.0.0.1:8080/wp-config.php
# Expected: Blank page or 403 error (NOT file content)
```

### 7.6 VirtualBox Port Forwarding

**Configuration → Network → Port Forwarding:**

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|------|----------|---------|-----------|----------|------------|
| HTTP | TCP | 127.0.0.1 | 8080 | (empty) | 80 |
| SSH | TCP | 127.0.0.1 | 2222 | (empty) | 2222 |
| FTP | TCP | 127.0.0.1 | 2121 | (empty) | 21 |
| FTP-Passive | TCP | 127.0.0.1 | 40000 | (empty) | 40000 |

---

## 8. BACKUP CONFIGURATION

### 8.1 Create Backup Directory
```bash
sudo mkdir -p /backup
sudo chmod 755 /backup
```

### 8.2 Create Backup Script
```bash
sudo nano /usr/local/bin/wordpress-backup.sh
```

Content:
```bash
#!/bin/bash

DATE=$(date +%Y-%m-%d_%H-%M)
BACKUP_DIR="/backup"
BACKUP_FILE="$BACKUP_DIR/wordpress-backup-$DATE.tar.gz"
LOG_FILE="/var/log/backup.log"
DB_NAME="wordpress"

mysqldump --defaults-extra-file=/root/.my.cnf $DB_NAME > /tmp/wordpress-db-$DATE.sql

tar -czf $BACKUP_FILE /tmp/wordpress-db-$DATE.sql 2>/dev/null

rm /tmp/wordpress-db-$DATE.sql

echo "[$(date '+%Y-%m-%d %H:%M:%S')] Backup successful: $BACKUP_FILE" >> $LOG_FILE

echo "Backup créé avec succès : $BACKUP_FILE"
```

**Make executable:**
```bash
sudo chmod +x /usr/local/bin/wordpress-backup.sh
```

**Test script:**
```bash
sudo /usr/local/bin/wordpress-backup.sh
ls -lh /backup/
cat /var/log/backup.log
```

### 8.3 Configure Cron Job
```bash
sudo crontab -e
```

Add line:
```
0 0 * * * /usr/local/bin/wordpress-backup.sh >> /var/log/backup.log 2>&1
```

**Verify cron:**
```bash
sudo crontab -l
```

### 8.4 Configure anacron (for missed backups)
```bash
sudo nano /etc/anacrontab
```

Add line:
```
1  5  backup.daily  /usr/local/bin/wordpress-backup.sh >> /var/log/backup.log 2>&1
```

**How it works:**
- If VM is running at 00:00 → cron executes backup
- If VM was off at 00:00 → anacron executes backup 5 minutes after boot

### 8.5 Set Timezone
```bash
sudo timedatectl set-timezone Europe/Paris
timedatectl
```

### 8.6 Verify Backup Access via FTP
```bash
ftp localhost
# Login: nami
ls
get wordpress-backup-2026-02-08_12-30.tar.gz
quit
```

---

## 9. EXPORT AND SUBMISSION

### 9.1 Export VM

**Steps:**
1. Shutdown VM:
```bash
sudo shutdown -h now
```

2. In VirtualBox:
   - Select your VM
   - File → Export Appliance
   - Format: OVA 1.0 or 2.0
   - Destination: Choose location (e.g., `~/ubuntu-server.ova`)
   - Click "Export"

⏳ Export takes 5-15 minutes depending on VM size.

### 9.2 Generate SHA1
```bash
cd ~
sha1sum ubuntu-server.ova > DeepInSystem.sha1
```

**Verify:**
```bash
cat DeepInSystem.sha1 | cat -e
# Expected: <hash> ubuntu-server.ova$
```

**Test SHA1 integrity:**
```bash
sha1sum -c DeepInSystem.sha1
# Expected: ubuntu-server.ova: Réussi
```

### 9.3 Create README.md

(This file you're reading!)

### 9.4 Repository Structure
```
your-repo/
├── DeepInSystem.sha1
└── README.md
```

**⚠️ Important:** 
- The `.ova` file is NOT pushed to Git (too large)
- Store it safely for audit (external drive, cloud, USB)

### 9.5 Git Submission
```bash
git init
git add DeepInSystem.sha1 README.md
git commit -m "Add Deep In System VM SHA1 and documentation"
git remote add origin <your-repo-url>
git push -u origin main
```

---

## 10. AUDIT CHECKLIST

### 10.1 Pre-Audit Verification

**Files ready:**
- [ ] DeepInSystem.sha1 in repository
- [ ] README.md in repository
- [ ] ubuntu-server.ova saved safely
- [ ] SSH private key `luffy_ed25519` accessible

**Passwords noted:**
- [ ] zoro password
- [ ] nami password
- [ ] WordPress admin password
- [ ] MySQL wpuser password

### 10.2 Virtual Machine Part
```bash
# Ubuntu version
cat /etc/os-release | grep -E "PRETTY_NAME|VERSION_ID"
# Expected: Ubuntu 24.04 LTS

# Not Desktop
dpkg -l ubuntu-desktop
# Expected: no packages found

# Partitions
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT
df -h | grep -E "/$|/home|/backup"
# Expected: swap 4G, / 15G, /home 5G, /backup 6G (±0.5G OK)

# Hostname
hostname
# Expected: {username}-host

# User and sudo
whoami
id
# Expected: In sudo group
```

### 10.3 Network Part
```bash
# Static IP configuration
cat /etc/netplan/*.yaml
# Expected: dhcp4: no, static IP

# No dynamic IPv4
ip -4 a | grep dynamic
# Expected: No result (IPv6 dynamic is OK)

# Internet connectivity
ping -c 5 google.com
# Expected: 0% packet loss
```

### 10.4 Security Part
```bash
# SSH configuration
sudo grep "^PermitRootLogin" /etc/ssh/sshd_config
# Expected: PermitRootLogin no

sudo grep "^Port" /etc/ssh/sshd_config
# Expected: Port 2222

# Firewall
sudo ufw status verbose
# Expected: Active, ports justified

# MySQL not exposed
sudo ufw status | grep 3306
# Expected: No result
```

### 10.5 User Management Part
```bash
# luffy - sudoer with SSH key
groups luffy
# Expected: luffy : luffy sudo

sudo cat /home/luffy/.ssh/authorized_keys
# Expected: ssh-ed25519 AAAA...

# Test from host PC
ssh -i ~/.ssh/luffy_ed25519 luffy@127.0.0.1 -p 2222
sudo whoami
# Expected: root

# zoro - non-sudoer with password
groups zoro
# Expected: zoro : zoro (no sudo)

ssh zoro@127.0.0.1 -p 2222
sudo whoami
# Expected: not in sudoers file

# nami - FTP user
id nami
sudo passwd -S nami
# Expected: User exists with password
```

### 10.6 Services Part (FTP)
```bash
# Create test file
sudo touch /backup/audit-check

# Test nami FTP access
ftp localhost
# Login: nami, Password: [your-password]
# Commands: ls, get audit-check, quit
# Expected: File visible and downloadable

# Test anonymous (must fail)
ftp localhost
# Login: anonymous, Password: [empty]
# Expected: 530 Login incorrect
```

### 10.7 Database Part
```bash
# MySQL running
sudo systemctl status mysql
# Expected: active (running)

# Root localhost only
sudo mysql -e "SELECT User, Host FROM mysql.user WHERE User='root';"
# Expected: Host = localhost

# MySQL local binding
sudo netstat -tlnp | grep mysql
# Expected: 127.0.0.1:3306 (NOT 0.0.0.0)

# WordPress uses non-root user
sudo grep "DB_USER" /var/www/html/wp-config.php
# Expected: NOT root
```

### 10.8 WordPress Part

**Browser tests (from host PC):**
```
http://127.0.0.1:8080/
# Expected: WordPress site functional

http://127.0.0.1:8080/wp-admin
# Expected: Login page, can create posts, users

http://127.0.0.1:8080/wp-config.php
# Expected: Blank page or 403 (NOT file content)
```

### 10.9 Backup Part
```bash
# Script exists and executable
ls -lh /usr/local/bin/wordpress-backup.sh
# Expected: -rwxr-xr-x

# Cron configured
sudo crontab -l
# Expected: 0 0 * * * /usr/local/bin/wordpress-backup.sh ...

# Backups exist
ls -lh /backup/
# Expected: wordpress-backup-YYYY-MM-DD*.tar.gz files

# Logs exist
cat /var/log/backup.log
# Expected: [date time] Backup successful messages

# Manual test
sudo /usr/local/bin/wordpress-backup.sh
ls -lh /backup/
# Expected: New backup created
```

### 10.10 Practical Test: Create User "kratos"

**Time limit: < 10 minutes**

**Procedure:**
```bash
# 1. Generate SSH key
ssh-keygen -t ed25519 -f ~/.ssh/kratos_key -N ""

# 2. Create user
sudo useradd -m -s /bin/bash kratos

# 3. Setup SSH directory
sudo mkdir -p /home/kratos/.ssh

# 4. Copy public key
sudo cp ~/.ssh/kratos_key.pub /home/kratos/.ssh/authorized_keys

# 5. Set permissions
sudo chown -R kratos:kratos /home/kratos/.ssh
sudo chmod 700 /home/kratos/.ssh
sudo chmod 600 /home/kratos/.ssh/authorized_keys

# 6. Add to sudo group
sudo usermod -aG sudo kratos

# 7. Test connection
ssh -i ~/.ssh/kratos_key kratos@localhost -p 2222
sudo whoami
# Expected: root
exit
```

---

## 11. TROUBLESHOOTING

### 11.1 SSH Key Issues

**Problem:** SSH asks for password despite key configuration

**Solution:**
1. Verify complete key format in authorized_keys:
```bash
sudo cat /home/luffy/.ssh/authorized_keys
# Must include: ssh-ed25519 AAAA...key... luffy@hostname
```

2. Check permissions:
```bash
ls -la /home/luffy/.ssh/
# .ssh directory: drwx------ (700)
# authorized_keys: -rw------- (600)
```

3. Verify SSH config:
```bash
sudo grep "PubkeyAuthentication" /etc/ssh/sshd_config
# Expected: PubkeyAuthentication yes
```

### 11.2 Network Issues

**Problem:** No Internet in VM

**Solution:**
1. Verify NAT mode in VirtualBox
2. Check netplan configuration:
```bash
sudo cat /etc/netplan/*.yaml
# Verify gateway: 10.0.2.2 for NAT
```

3. Reapply network:
```bash
sudo netplan apply
```

### 11.3 MySQL Remote Access

**Problem:** MySQL accessible from outside

**Solution:**
```bash
# Check bind address
sudo grep "bind-address" /etc/mysql/mysql.conf.d/mysqld.cnf
# Must be: 127.0.0.1

# Restart MySQL
sudo systemctl restart mysql
```

### 11.4 WordPress Installation

**Problem:** 404 error or PHP not executing

**Solution:**
```bash
# Enable PHP module
sudo a2enmod php8.3

# Set correct DirectoryIndex
sudo nano /etc/apache2/mods-enabled/dir.conf
# index.php must be FIRST

# Fix permissions
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html

# Restart Apache
sudo systemctl restart apache2
```

### 11.5 FTP Connection Issues

**Problem:** Cannot connect to FTP

**Solution:**
1. Check vsftpd running:
```bash
sudo systemctl status vsftpd
```

2. Verify port forwarding in VirtualBox
3. Check firewall:
```bash
sudo ufw status | grep -E "21|40000"
```

---

## 12. IMPORTANT NOTES FOR AUDIT

### 12.1 Critical Points

**❌ INSTANT FAIL conditions:**
- SHA1 mismatch
- Anonymous FTP access enabled
- wp-config.php publicly accessible
- MySQL accessible from outside
- Root can SSH login
- Failed kratos practical test

### 12.2 Files to Provide

**For auditor:**
1. Private SSH key: `~/.ssh/luffy_ed25519`
2. Passwords for:
   - zoro
   - nami
   - WordPress admin
3. VM file location: `ubuntu-server.ova`

### 12.3 IPv6 Dynamic Address

**Question:** "Why is there 'dynamic' in `ip a | grep dynamic`?"

**Answer:** "That's IPv6 auto-configuration (SLAAC), which is normal. My IPv4 address is static as required. You can verify with `ip -4 a` which shows no dynamic IPv4 addresses."

### 12.4 Time Synchronization

**Timezone:** Europe/Paris
```bash
timedatectl
# Backup logs will show correct local time
```

### 12.5 Backup System

**Two mechanisms ensure backups:**
1. **cron:** Runs at 00:00 if VM is running
2. **anacron:** Catches missed backups after boot

This provides redundancy if VM is occasionally offline.

---

## PROJECT INFORMATION

**VM Details:**
- OS: Ubuntu 24.04 LTS Server
- Hostname: {username}-host
- Disk: 30GB (swap 4GB, / 15GB, /home 5GB, /backup 6GB)
- Network: Static IP 10.0.2.15/24 (NAT mode)

**Services:**
- SSH: Port 2222 (root login disabled)
- Apache: Port 80 (WordPress)
- MySQL: Port 3306 (localhost only)
- FTP: Ports 21, 20, 40000-40100 (vsftpd)

**Users:**
- Main user: {your-login} (sudoer)
- luffy: SSH key auth (sudoer)
- zoro: Password auth (non-sudoer)
- nami: FTP only (read-only /backup)

**Backup:**
- Schedule: Daily at 00:00 (cron + anacron)
- Location: /backup/wordpress-backup-YYYY-MM-DD_HH-MM.tar.gz
- Logs: /var/log/backup.log
- FTP accessible by nami user

---

**Project completed:** February 2026

---

## END OF README