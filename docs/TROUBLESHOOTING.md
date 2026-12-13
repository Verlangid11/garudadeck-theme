# Troubleshooting / Bantuan

## Panel not found / Panel tidak ketemu

EN: installer auto searches common paths. Set manually:

```bash
PANEL_DIR=/var/www/panel bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) check
```

ID: installer cari otomatis di path umum. Set manual:

```bash
PANEL_DIR=/var/www/panel bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) check
```

## Permission / Hak akses

EN: rerun as root or via sudo. The wrapper auto elevates when sudo exists.

ID: ulangi sebagai root atau via sudo. Wrapper otomatis naik hak bila sudo ada.

## PHP version / Versi PHP

EN: need 8.2 or 8.3. Check with:

```bash
php -v
php -m | grep -i pdo_mysql
```

ID: butuh 8.2 atau 8.3. Cek dengan:

```bash
php -v
php -m | grep -i pdo_mysql
```

## Package pull / Tarik paket gagal

EN: check connection, retry. Force API mode without docker:

```bash
GARUDADECK_FORCE_API=1 bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
```

ID: cek koneksi, ulangi. Paksa mode API tanpa docker:

```bash
GARUDADECK_FORCE_API=1 bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
```

## Rollback

EN: automatic on mid-install failure. Manual:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) rollback
```

EN: rollback restores old code plus database snapshot. Update pulls latest without wiping server data. Reinstall is full reinstall but `.env` and server database stay safe. Uninstall is different, it is the realtime reverse of install: delete all Garuda Deck builds and install official vanilla Pterodactyl, no theme left, server data kept:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) uninstall
```

ID: otomatis bila gagal di tengah install. Manual:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) rollback
```

ID: rollback mengembalikan snapshot lama kode plus database. Update tarik versi terbaru tanpa hapus data server. Reinstall pasang ulang penuh tapi `.env` dan database server tetap aman. Uninstall beda, ia kebalikan realtime dari install: hapus semua build Garuda Deck dan pasang vanilla Pterodactyl resmi, tanpa sisa theme, data server tetap:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) uninstall
```

## Hardening berat dilewati / Heavy hardening skipped

EN: heavy hardening is skipped when free disk is below about 12 GB, or when old server data plus 2 GB does not fit. Light hardening still runs. Free some disk, or reinstall with `GD_XFS_SIZE` after checking capacity. Running servers are never migrated by force.

ID: hardening berat dilewati bila sisa disk di bawah sekitar 12 GB, atau data server lama plus 2 GB tidak muat. Hardening ringan tetap jalan. Kosongkan disk, atau install ulang dengan `GD_XFS_SIZE` setelah cek kapasitas. Server yang jalan tidak pernah dimigrasi paksa.

## Wings restart ditunda / Wings restart postponed

EN: the Wings config was written but the restart was postponed because servers are running. Restart when safe:

```bash
systemctl restart wings
```

ID: config Wings sudah ditulis tapi restart ditunda karena ada server jalan. Restart saat aman:

```bash
systemctl restart wings
```

## Server lama belum masuk kuota / Old servers not in quota yet

EN: only stopped servers migrate automatically. Stop the server, wait up to one minute for cron, then check the log:

```bash
tail -f /var/log/pterodactyl/quota-sync.log
```

ID: hanya server mati yang dimigrasi otomatis. Stop server, tunggu cron sampai satu menit, lalu cek log:

```bash
tail -f /var/log/pterodactyl/quota-sync.log
```

## Matikan hardening / Disable hardening

EN: run install or reinstall with `GARUDADECK_HARDEN=0`. This prevents future hardening, it does not undo existing mounts.

ID: jalankan install atau reinstall dengan `GARUDADECK_HARDEN=0`. Ini mencegah hardening berikutnya, bukan melepas mount yang sudah ada.

## Ukuran XFS / XFS size

EN: default is 70% of free disk, minimum 10 GB, with 2 GB headroom. Override before install:

```bash
GD_XFS_SIZE=100G bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
```

ID: default 70% sisa disk, minimal 10 GB, cadangan 2 GB. Atur sebelum install:

```bash
GD_XFS_SIZE=100G bash <(curl -fsSL https://raw.githubusercontent.com/Verlangid11/garudadeck-theme/main/install.sh) install
```
