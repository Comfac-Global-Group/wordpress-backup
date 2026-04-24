# UpdraftPlus Plugin Analysis

**Version**: 1.26.3 | **License**: GPLv3 | **Location**: `/updraftplus/`

---

## Overview

UpdraftPlus is a mature WordPress backup/restore plugin supporting 26 storage backends, flexible scheduling via WordPress cron, and optional encryption. It ships as a ~31 MB package with 842 PHP files, a large set of third-party vendor libraries, and an extensive admin UI.

---

## Directory Structure

```
updraftplus/
├── central/          # UpdraftCentral remote management
├── css/              # Admin stylesheets
├── images/           # Icons and UI graphics
├── includes/         # Core library classes
├── js/               # Admin JavaScript
├── languages/        # 80+ translation files
├── methods/          # Storage backend implementations (26 backends)
├── templates/        # Admin Handlebars templates
├── vendor/           # Third-party PHP libraries
├── updraftplus.php   # Plugin entry point (17 KB)
├── class-updraftplus.php  # Core engine (332 KB)
├── admin.php         # Admin interface (364 KB)
├── backup.php        # Backup logic (238 KB)
├── restorer.php      # Restore logic (259 KB)
└── readme.txt        # Documentation (177 KB)
```

---

## Free Storage Backends

| Method | File | Notes |
|--------|------|-------|
| Amazon S3 | `methods/s3.php` | Full AWS SDK support |
| S3-Compatible | `methods/s3generic.php` | Any S3-compatible endpoint |
| Google Drive | `methods/googledrive.php` | OAuth2 |
| Dropbox | `methods/dropbox.php` | OAuth2 |
| FTP | `methods/ftp.php` | Active/passive, custom port; unencrypted |
| Rackspace Cloud Files | `methods/cloudfiles.php` | OpenStack |
| DreamObjects | `methods/dreamobjects.php` | S3-compatible |
| OpenStack Swift | `methods/openstack.php` | Generic OpenStack |
| Email | `methods/email.php` | Up to 20 MB attachment |
| Remote Send | `methods/remotesend.php` | Push to another WP site |
| **Local directory** | *(built-in)* | **Used for NAS via OS-level mount** |

---

## Scheduling

Implemented via WordPress cron hooks defined in `updraftplus.php`.

**Available intervals**: Hourly · Every 2h · Every 4h · Every 8h · Every 12h · Daily · Weekly · Fortnightly · Monthly

**Cron hooks**:
- `updraft_backup` — file backup
- `updraft_backup_database` — database-only backup
- `updraft_backup_resume` — resume interrupted job
- `updraft_backupnow_backup` / `updraft_backupnow_backup_database` — manual triggers

**Resumption engine** (`includes/class-job-scheduler.php`): detects stalled jobs, reschedules with back-off (min 60 s, max 900 s on overlap), uses WordPress transients and file-modification checks as semaphores.

> **Note**: WordPress cron fires on page visits; on low-traffic sites use a real system cron for reliability (see Step 4 below).

---

## NAS Integration (Free — No Premium Required)

The strategy: mount the NAS share at the OS level on the WordPress server, then point UpdraftPlus at that mount path as a **local directory**. No premium license needed.

### Step 1 — Install required packages on the WordPress server

```bash
# For SMB/CIFS shares (Synology, QNAP, Windows, TrueNAS)
sudo apt install cifs-utils

# For NFS shares (TrueNAS, Linux-based NAS)
sudo apt install nfs-common
```

### Step 2 — Create a credentials file (SMB only)

Store NAS credentials outside the web root so they are not readable by PHP:

```bash
sudo nano /etc/nas-backup-creds
```

```
username=wp-backup
password=yourpassword
domain=WORKGROUP
```

```bash
sudo chmod 600 /etc/nas-backup-creds
```

### Step 3 — Create the mount point and add to /etc/fstab

```bash
sudo mkdir -p /mnt/nas-backups
```

**SMB/CIFS example** (edit `/etc/fstab`):
```
//192.168.1.100/backups  /mnt/nas-backups  cifs  credentials=/etc/nas-backup-creds,uid=www-data,gid=www-data,iocharset=utf8,_netdev  0  0
```

**NFS example** (edit `/etc/fstab`):
```
192.168.1.100:/volume1/backups  /mnt/nas-backups  nfs  defaults,_netdev  0  0
```

> Replace `192.168.1.100` with your NAS IP, and the share path with your actual share name.
> `_netdev` tells the OS to wait for the network before mounting — important on boot.

**Test the mount before rebooting:**
```bash
sudo mount -a
ls /mnt/nas-backups
```

### Step 4 — Configure UpdraftPlus to use the mount

1. WordPress Admin → Settings → UpdraftPlus Backups
2. Under **Remote Storage**, choose **"More options / More storage"** → select **"Directory (Local)"** (or just set a custom local path)
3. Set the directory to `/mnt/nas-backups/wordpress-backup/`
4. Set **Files backup schedule** and **Database backup schedule** (e.g. Daily)
5. Set **Retain this many scheduled backups**: 4–8 copies
6. Click **Save Changes**

### Step 5 — Harden WP-Cron for reliable scheduling (recommended)

WordPress cron only fires on page visits. On low-traffic sites, scheduled backups can be delayed or missed. Fix with a real system cron:

Disable the built-in WP-Cron in `wp-config.php`:
```php
define('DISABLE_WP_CRON', true);
```

Add a system cron entry (`crontab -e` as `www-data` or via `/etc/cron.d/`):
```
*/15 * * * * www-data /usr/bin/php /var/www/html/wp-cron.php > /dev/null 2>&1
```

This runs WP-Cron every 15 minutes, ensuring UpdraftPlus fires on schedule regardless of traffic.

---

## NAS Setup Notes by Device

| NAS | SMB share path format | NFS export format |
|-----|-----------------------|-------------------|
| Synology DSM | `//nas-ip/ShareName` | `nas-ip:/volume1/ShareName` |
| QNAP QTS | `//nas-ip/ShareName` | `nas-ip:/share/ShareName` |
| TrueNAS SCALE | `//nas-ip/DatasetName` | `nas-ip:/mnt/pool/dataset` |
| Linux (Samba) | `//nas-ip/share` | `nas-ip:/srv/share` |

Enable SMB on the NAS and create a dedicated user (`wp-backup`) with write access to the backup share only. On Synology: Control Panel → Shared Folders → Edit Permissions. On QNAP: Storage & Snapshots → Shared Folders.

---

## Security Notes

- Use a dedicated low-privilege NAS user for backups — write access to the backup folder only
- Keep credentials in `/etc/nas-backup-creds` with `chmod 600`, not in `wp-config.php` or the web root
- Credentials stored in WordPress options table; encrypt the database at rest separately
- Safe unserialization library (`brumann/polyfill-unserialize`) prevents PHP object injection during restore
- CA certificate bundle (`includes/cacert.pem`) is bundled for SSL verification on cloud backends

---

## Backup File Storage

Backups are staged in `wp-content/updraft/` before being written to the destination. Logs are written per-job (identified by nonce) in that same directory. The directory should not be publicly accessible — UpdraftPlus writes an `.htaccess` file to protect it on Apache.

---

## Key Third-Party Libraries

| Library | Purpose |
|---------|---------|
| `phpseclib/phpseclib` | SSH2 / SFTP (Premium backend) |
| `guzzlehttp/guzzle` | HTTP client for cloud API calls |
| `rackspace/php-opencloud` | Rackspace SDK |
| `eher/oauth` | OAuth for Dropbox/Google |
| `paragonie/random_compat` | Secure random generation |
| `brumann/polyfill-unserialize` | Safe PHP unserialization |
