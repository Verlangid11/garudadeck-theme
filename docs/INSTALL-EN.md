# Install Guide EN

## 1. Enter VPS

```bash
ssh user@your-vps-ip
```

## 2. Compatibility check

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) en check
```

Changes nothing. On failure, fix the message then retry.

Smart behavior:

- Detects VPS virtualization and arch, prints it before checks.
- Default OS: Ubuntu 20.04, 22.04, 24.04, Debian 11, 12.
- Extended and unknown Linux: warning only, continue when panel 1.11 to 1.15 and PHP 8.2 or 8.3 pass.
- Auto searches panel in common paths plus up to 4 levels under `/var/www`, `/srv`, `/opt`, `/home`.

## 3. Install

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh)
```

Choose language first, then number 1.

Force English without menu:

```bash
GARUDADECK_LANG=en bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
```

### Automatic hardening

Install and reinstall now run node hardening automatically, with no extra menu.

- Light: exact Wings limits, `cpu_burst` off, swap if missing.
- Heavy: XFS project quota per server, `xfs-store`, quota sync every minute.
- Smart: direct XFS, active `xfs-store`, fresh install, or old volumes. Only stopped servers migrate automatically.
- If servers are running, the Wings restart is postponed. If disk is too small, heavy is skipped and light stays active.
- XFS image defaults to 70% of free disk, minimum 10 GB, with 2 GB headroom. Set `GD_XFS_SIZE` to override.
- Opt out with `GARUDADECK_HARDEN=0`.

Check the log: `tail -f /var/log/pterodactyl/quota-sync.log`.

## 4. Open panel

Refresh browser. Photo login with Garuda Deck image, name **Garuda Deck**, watermark **Garuda Deck by verlangid from Indonesia**.

## 5. On error

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) rollback
```

Or choose menu number 4. Rollback restores old code plus database snapshot.

## 6. Update, no data wiped

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) update
```

Or choose menu number 7. Pull the latest theme plus hardening backend without wiping server data.

## 7. Reinstall, data stays safe

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) reinstall
```

Or choose menu number 8. Full reinstall, `.env` and server database stay safe.

## 8. Uninstall theme, keep data

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) uninstall
```

Or choose menu number 6. Uninstall is the realtime reverse of install: delete all Garuda Deck builds, install official vanilla Pterodactyl 1.15.2, no photo, no watermark, no announcement, no custom domain, server data kept, safety backup first.

## Notes

- `.env`, storage, and target database are kept, except panel name set to Garuda Deck.
- Backup stored safely, rollback available.
- Hardening backup is at `/root/pterodactyl-hardening-backups`.
- No token needed, package comes from public GHCR.
