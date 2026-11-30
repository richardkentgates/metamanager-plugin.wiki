# Installation

---

## Requirements

| Component | Minimum | Notes |
|-----------|---------|-------|
| OS | Linux | systemd required; tested on Ubuntu 22.04+, Debian 12+, AlmaLinux/Rocky/RHEL 9+ |
| bash | 5.0+ | Required by daemon scripts. Ubuntu 18.04 (bash 4.4) is not supported. |
| WordPress | 6.0+ | |
| PHP | 8.0+ | |
| ExifTool | any | `libimage-exiftool-perl` (apt) or `perl-Image-ExifTool` (dnf via EPEL) |
| jpegtran | any | `libjpeg-turbo-progs` (apt) or `libjpeg-turbo-utils` (dnf) |
| optipng | any | `optipng` — in EPEL 9 for RHEL-based systems |
| cwebp | any | `webp` (apt) or `libwebp-tools` (dnf via CRB) |
| ffmpeg | any | Required for video container remux; optional for other features |
| inotify-tools | any | `inotify-tools` — in EPEL 9 for RHEL-based systems |
| jq | any | JSON parsing in daemon scripts |
| systemd | v232+ | Required for `ProtectSystem=strict` and `ReadWritePaths=` |

---

## Step 1: Install the Daemon Package

### Option A: From apt repository (Debian/Ubuntu)

```bash
# Import the GPG key
sudo wget -q -O /usr/share/keyrings/gcm-repo-key.gpg https://apt.richardkentgates.com/gcm-repo-key.gpg

# Add the apt repository
echo "deb [signed-by=/usr/share/keyrings/gcm-repo-key.gpg] https://apt.richardkentgates.com stable main" | sudo tee /etc/apt/sources.list.d/metamanager.list

# Install
sudo apt update && sudo apt install metamanager
```

### Option B: Manual installation

```bash
git clone https://github.com/richardkentgates/metamanager.git
cd metamanager
sudo bash metamanager-install.sh --wp-path /srv/www/wordpress
```

---

## Step 2: Install the WordPress Plugin

### Option A: From GitHub release

```bash
wget https://github.com/richardkentgates/metamanager-plugin/releases/latest/download/metamanager.zip
wp plugin install metamanager.zip --activate
```

### Option B: Manual installation

```bash
git clone https://github.com/richardkentgates/metamanager-plugin.git
cp -r metamanager-plugin /path/to/wordpress/wp-content/plugins/metamanager
wp plugin activate metamanager
```

---

## Step 3: Verify Installation

```bash
# Check daemon status
systemctl status metamanager-compress-daemon
systemctl status metamanager-meta-daemon

# Check plugin status
wp plugin status metamanager
```

---

## Updating

Updates appear natively in **Dashboard → Updates** when a new release is published on GitHub. After updating, restart the OS daemons:

```bash
sudo systemctl restart metamanager-compress-daemon metamanager-meta-daemon
```
