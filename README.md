# deep-in-system — Ubuntu Server Lab

> **Project:** deep-in-system (sysadmin / DevOps lab)
>
> **Goal:** Document a full Ubuntu Server (LTS) installation, network, security, services, and backup setup so you can audit and reproduce the environment. This README is both a project report and an implementation guide.

---

## Table of Contents

1. Project overview
2. Objectives
3. VM specification (what I used)
4. Files in this repo
5. Quick verification checklist
6. Step-by-step implementation log (chronological)

   * Pre-install notes
   * Installation (manual partitioning)
   * Network configuration (static IP)
   * SSH and security hardening
   * User management
   * Services: FTP, MySQL, WordPress
   * Backup cron configuration
   * Final verification & audit
7. Important commands (copyable)
8. Partition table and disk layout
9. Firewall and open ports audit
10. MySQL and WordPress details
11. Backup & restore instructions
12. Exporting VM & audit submission
13. Troubleshooting notes
14. What I learned
15. Next steps & bonuses

---

## 1) Project overview

This project involves setting up an Ubuntu Server LTS virtual machine in VirtualBox with a 30GB disk. The initial steps include creating the VM, configuring manual disk partitions, and setting the system hostname and primary user. The goal is to build a secure, networked server environment running essential services like FTP, MySQL, and WordPress, with proper user management, firewall configuration, and automated backups. This documentation will track the complete installation and configuration process to ensure reproducibility and audit readiness.

## 2) Objectives

* [ ] Install Ubuntu Server LTS in VirtualBox (30GB disk)
* [ ] Manual partitions: swap 4G, / 15G, /home 5G, /backup 6G
* [ ] Hostname: `kada-host`
* [ ] Static private IP configured
* [ ] SSH root login disabled; port changed to 2222
* [ ] Firewall configured; closed all incoming ports; opened only used ports.
* [ ] Create users `luffy` (pubkey, sudo) and `zoro` (password, no sudo)
* [ ] FTP server + `nami` user (read-only access to /backup)
* [ ] MySQL installed, remote root disabled, WordPress DB user created
* [ ] WordPress installed at web root `/var/www/html`
* [ ] Daily backup cron job that stores files in `/backup` with log to `/var/log/backup.log`
* [ ] Exported VM and pushed `deep-in-system.sha1`

## 3) VM specification

* VirtualBox version: `7.2.4`
* VM name (label): `kada-host`
* ISO: `ubuntu-24.04.3-live-server-amd64.iso`
* CPU Allocation: 2 vCPUs
* RAM Allocation: 2 GB
* Disk: 30 GB (VDI, dynamically allocated)

## 4) Files in this repo

```
README.md
docs/
  01-installation.md
  02-networking.md
  03-security.md
  04-users.md
  05-services.md
  06-mysql-wordpress.md
  07-backup.md
screenshots/
deep-in-system.sha1
```

## 5) Quick verification checklist

Commands to run to confirm the important facts (copy/paste):

```bash
# Hostname
hostnamectl
# Disk layout
lsblk
sudo fdisk -l
# Mounted partitions
df -hT
# IP configuration
ip addr show
# SSH port
sudo ss -tlnp | grep ssh
# Firewall rules
sudo ufw status verbose
# Running services
sudo systemctl status mysql
sudo systemctl status vsftpd
# WordPress reachable
curl -I http://localhost/
# Backup files
ls -lh /backup
# Backup logs
tail -n 50 /var/log/backup.log
```

---

## 6) Step-by-step implementation log (chronological)

### Entry template (for each step)

```
DATE: YYYY-MM-DD
STEP: short title
GOAL: what I want to achieve
NOTES: problems, how I resolved them, and what to do next
```
DOCS: See details of steps taken.


#### Virtual Machine Installation and Manual Partitioning

```
DATE: 2025-11-24
STEP: Prepare VirtualBox VM and Manual Partitioning
GOAL: Create swap 4G, / 15G, /home 5G, /backup 6G
NOTES: VT-x conflict, solution documented.
```
DOCS: See detailed partitioning in [docs/01-installation.md](docs/01-installation.md)

---

#### Network Configuration, Static Private IP Setting
```
DATE: 2025-11-26
STEP: Configure Static Private IP
GOAL: Set static IP and Ping Google
NOTES: Netplan config, applied successfully.
```
DOCS: See network configuration in [docs/02-networking.md](docs/02-networking.md)

