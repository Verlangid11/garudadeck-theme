# GarudaDeck Installer

<p align="center">
  <img src="garudadeck-logo.png" width="180" alt="GarudaDeck logo by verlangid">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/panel-1.15.2-c8102e?style=for-the-badge" alt="panel">
  <img src="https://img.shields.io/badge/release-v1.15.2--fix4-35c26e?style=for-the-badge" alt="release">
  <img src="https://img.shields.io/badge/ubuntu-20.04_22.04_24.04-141414?style=for-the-badge" alt="ubuntu">
  <img src="https://img.shields.io/badge/debian-11_12-141414?style=for-the-badge" alt="debian">
  <img src="https://img.shields.io/badge/php-8.2_8.3-d4a017?style=for-the-badge" alt="php">
  <img src="https://img.shields.io/badge/i18n-en_id-35c26e?style=for-the-badge" alt="i18n">
  <img src="https://img.shields.io/badge/install-1_command-35c26e?style=for-the-badge" alt="install">
</p>

<p align="center"><b>Smart fast Garuda Deck 1.15.2 installer, release v1.15.2-fix4. Bilingual: English and Indonesia.</b></p>

English: full guide in [docs/README-EN.md](docs/README-EN.md).
Indonesia: panduan penuh di [docs/README-ID.md](docs/README-ID.md).

One command installs full **Garuda Deck 1.15.2** panel. Installer release **v1.15.2-fix4**, name stays **GarudaDeck**, MIT license.

Result: photo login with Garuda Deck image, name **Garuda Deck** everywhere, website photo and icons replaced with Garuda Deck logo, title **Garuda Deck | Game Server & Application Hosting**, description **Garuda Deck, panel hosting server game dan aplikasi by verlangid from Indonesia**. Watermark on every side: **Garuda Deck by verlangid from Indonesia**, covering login, client, server, and admin.

## Install / Instal

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh)
```

Language menu first / Menu bahasa dulu:

- `[1]` Indonesia (default)
- `[2]` English

Action menu / Menu aksi: `0` language / bahasa, `1` install, `2` check / cek, `3` backup, `4` rollback, `6` uninstall full reverse to stock / lepas total ke default, `7` update theme and hardening backend without wiping server data / update tema dan backend hardening tanpa hapus data server, `8` full reinstall but `.env` and server database stay safe / install ulang penuh tapi `.env` dan database server tetap aman, `5` exit / keluar. Rollback restores old snapshot code plus database / mengembalikan snapshot lama kode plus database. Uninstall reverse of install, back to stock Pterodactyl default / kebalikan install, kembali ke Pterodactyl default.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) en install
GARUDADECK_LANG=id bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
PANEL_DIR=/var/www/panel bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh)
QUIET=1 bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh)
GARUDADECK_HARDEN=0 bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
GD_XFS_SIZE=100G bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
```

## Anti leak / Anti bocor

Install, reinstall, and update now run node hardening automatically. There is no extra menu. Update refreshes the theme and the hardening backend, without wiping server data.

- Light / ringan: exact Wings overhead, `cpu_burst` off, sane installer limits, swap if missing.
- Heavy / berat: XFS project quota per server, `xfs-store` bind mount, and quota sync every minute.
- Smart / cerdas: detects direct XFS, active `xfs-store`, fresh install, or old volumes. Fresh install mounts XFS at `volumes`. Old volumes get `xfs-store` and only stopped servers migrate automatically.
- Safe / aman: Wings config and fstab are backed up. If servers are running, the Wings restart is postponed. If disk is too small, heavy is skipped and light stays active.
- Size / ukuran: XFS image defaults to 70% of free disk, minimum 10 GB, with 2 GB headroom. Existing data plus 2 GB must fit, otherwise heavy is skipped. Override with `GD_XFS_SIZE`.
- Opt out / matikan: `GARUDADECK_HARDEN=0`.
- Log: `tail -f /var/log/pterodactyl/quota-sync.log`.

ID: Install, reinstall, dan update sekarang menjalankan hardening node otomatis, tanpa menu tambahan. Update memperbarui tema dan backend hardening, tanpa hapus data server. Ringan: limit Wings pas, `cpu_burst` mati, swap. Berat: XFS project quota per server plus sync tiap menit. Cerdas: deteksi XFS langsung, `xfs-store` aktif, install baru, atau volume lama. Hanya server mati yang dimigrasi otomatis. Config Wings dan fstab dibackup. Kalau server jalan, restart Wings ditunda. Kalau disk kurang, obat berat dilewati dan obat ringan tetap aktif. Ukuran XFS default 70% sisa disk, minimal 10 GB, cadangan 2 GB. Bisa diatur lewat `GD_XFS_SIZE`. Matikan dengan `GARUDADECK_HARDEN=0`.

## Structure / Struktur

Public repo layout is intentionally different from the private dist repo. Public only opens installer and theme focus, no internal paths.

- `install.sh`: smart bilingual wrapper via GHCR, no token.
- `docs/`: global guides, EN first then ID: `README-EN.md`, `README-ID.md`, `INSTALL-EN.md`, `INSTALL-ID.md`, `COMPATIBILITY.md`, `TROUBLESHOOTING.md`.
- `preview/panel/`: login, dashboard, account, admin screenshots.
- `preview/server/`: console, files, databases, startup, network proof.
- `brand/`: public logo copy.
- `assets/asli/`: original reference shots before Garuda Deck install.

Private repo keeps full build, payload, and release pipeline. Public repo never exposes private resources, internal paths, digests, tokens, or disk details.

## Preview

| Login | Dashboard | Console |
|---|---|---|
| ![login](preview/panel/01-login.png) | ![dashboard](preview/panel/02-dashboard.png) | ![console](preview/server/console.png) |

| Files | Databases | Network |
|---|---|---|
| ![files](preview/server/files.png) | ![databases](preview/server/databases.png) | ![network](preview/server/network.png) |

| Admin overview | Users | Servers |
|---|---|---|
| ![admin](preview/panel/07-admin-overview.png) | ![users](preview/panel/10-admin-users.png) | ![servers](preview/panel/11-admin-servers.png) |

| Domain | File JSON | Databases |
|---|---|---|
| ![domain](preview/server/domain.png) | ![json](preview/server/file-json.png) | ![databases](preview/server/databases.png) |

Full sets: [preview/panel/ 17 shots: login, dashboard, account, api, ssh, activity, admin](preview/panel/), [preview/server/ 15 shots: console, files, editors json md sql properties, databases, schedules, users, backups, network, settings, startup, activity, domain](preview/server/). All screenshots captured realtime from live Garuda Deck 1.15.2 at client.timpapanel.web.id.

## Requirements / Syarat

EN: Ubuntu 20.04, 22.04, 24.04 or Debian 11, 12 by default. Smart mode warns but continues on other Linux when panel and PHP pass. PHP 8.2 or 8.3, panel 1.11 to 1.15, root or sudo, 300 MB disk for the theme. Hardening needs about 12 GB free for a 10 GB XFS image plus 2 GB headroom, more when old servers exist. Extra tools are installed automatically. No Node or yarn on target.

ID: Default Ubuntu 20.04, 22.04, 24.04 atau Debian 11, 12. Mode cerdas memberi peringatan tapi lanjut di Linux lain selama panel dan PHP lolos. PHP 8.2 atau 8.3, panel 1.11 sampai 1.15, root atau sudo, disk 300 MB untuk tema. Hardening butuh sekitar 12 GB bebas untuk image XFS 10 GB plus cadangan 2 GB, lebih besar bila ada server lama. Alat tambahan dipasang otomatis. Node dan yarn tidak dibutuhkan.

## License / Lisensi

MIT. EN: Made by **verlangid** from Indonesia. ID: Dibuat oleh **verlangid** dari Indonesia.
