# Uninstall

---

## Admin Route

Go to **Plugins → Installed Plugins → Metamanager → Deactivate → Delete**.

If **Remove all data on uninstall** is enabled in **Metamanager → Settings → Uninstall**, deleting the plugin also removes:
- All Metamanager options
- All Metamanager post meta (17 keys)
- The `wp_metamanager_jobs` table
- The `metamanager-jobs/` queue directory
- Updater transients

**Disabled by default — data is preserved unless you explicitly opt in.**

---

## Removing the System Daemons

```bash
# Stop and disable daemons
sudo systemctl stop metamanager-compress-daemon metamanager-meta-daemon
sudo systemctl disable metamanager-compress-daemon metamanager-meta-daemon

# Remove service files
sudo rm /etc/systemd/system/metamanager-*.service
sudo systemctl daemon-reload

# Remove daemon scripts
sudo rm /usr/local/bin/metamanager-*-daemon.sh

# Remove job queue directory (if not already deleted via uninstall setting)
rm -rf /path/to/wordpress/wp-content/metamanager-jobs/
```

Or via the installer:

```bash
sudo bash metamanager-install.sh --uninstall --wp-path /srv/www/wordpress
```

---

## Manual SQL Cleanup

If the uninstall option was not enabled, you can manually remove the database table:

```sql
DROP TABLE IF EXISTS wp_metamanager_jobs;
```

And remove post meta keys:

```sql
DELETE FROM wp_postmeta WHERE meta_key LIKE '_mm_%';
```
