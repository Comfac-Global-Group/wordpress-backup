# UpdraftPlus — Self-Hosted Fork

A GPLv3 fork of the [UpdraftPlus WordPress Backup Plugin](https://wordpress.org/plugins/updraftplus/) (upstream version 1.26.3), configured for periodic backup to a NAS via SMB/NFS OS-level mount — no premium license required.

---

## What this fork changes

- Added [`plugin-analysis.md`](./plugin-analysis.md) — full plugin analysis and free NAS integration guide
- No functional code changes to the plugin itself

---

## NAS Backup Setup (Free — No Premium)

See [`plugin-analysis.md`](./plugin-analysis.md) for the full step-by-step guide. Summary:

1. Mount your NAS share on the WordPress server via SMB or NFS (`/etc/fstab`)
2. Point UpdraftPlus → Remote Storage → **Local Directory** at the mount path
3. Set a backup schedule (Daily recommended)
4. Replace WP-Cron with a real system cron for reliable scheduling

```bash
# Install mount tools
sudo apt install cifs-utils    # for SMB/CIFS
sudo apt install nfs-common    # for NFS

# Mount point
sudo mkdir -p /mnt/nas-backups

# /etc/fstab — SMB example
//192.168.1.100/backups  /mnt/nas-backups  cifs  credentials=/etc/nas-backup-creds,uid=www-data,gid=www-data,_netdev  0  0

# /etc/fstab — NFS example
192.168.1.100:/volume1/backups  /mnt/nas-backups  nfs  defaults,_netdev  0  0
```

---

## Upstream

- Official plugin: https://wordpress.org/plugins/updraftplus/
- Official site: https://updraftplus.com
- Original authors: TeamUpdraft, David Anderson

---

## License

This repository is licensed under the **GNU General Public License v3.0 or later** — see [`LICENSE`](./LICENSE).

This is consistent with the upstream plugin license. The copyright notices inside `updraftplus/updraftplus.php` are retained as required by the GPL:

```
Portions copyright 2011-25 David Anderson
Portions copyright 2010 Paul Kehrer
```

Vendor libraries bundled under `updraftplus/vendor/` carry their own licenses (MIT, Apache 2.0) — all GPL-compatible.
