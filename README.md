# Rilis

Tempat unduhan resmi dan umum untuk aplikasi di repo `callout`: **Perlin**, **VPN Connect**,
**DVPN**, **MGC Config** dan **Apro**. Repo ini publik, jadi tautannya bisa dibuka siapa saja tanpa
akun GitHub.

Aplikasinya juga membaca repo ini sendiri saat mencari versi baru, sebagai tempat kedua setelah
bucket `app-releases` di Supabase. Dua tempat ini berisi berkas yang sama persis.

## Isinya

```
app-releases/<app>/latest.json          versi terbaru dan alamat tiap berkasnya
app-releases/<app>/<versi>/<berkas>     installer, APK, SHA256SUMS.txt dan tanda tangannya
keys/                                   kunci publik untuk memeriksa berkas yang diunduh
```

`<app>` salah satu dari `perlin`, `vpn-connect`, `dvpn`, `camera` dan `apro`.

Alamat satu berkas, misalnya:

```
https://raw.githubusercontent.com/naidanamrep/release/main/app-releases/perlin/1.3.0/Perlin-1.3.0-windows.exe
```

## Kenapa ada dua tempat

Bucket Supabase memakai paket gratis: **50 MB per berkas**, 1 GB penyimpanan dan 5 GB unduhan per
bulan. Repo ini tidak punya batas itu (hanya 100 MB per berkas, batas GitHub). Jadi:

- Berkas di bawah 50 MB ada di **keduanya**. Aplikasi mengunduh dari bucket dulu; kalau bucket
  tidak bisa dihubungi atau kuotanya habis, aplikasi lanjut ke repo ini.
- Berkas di atas 50 MB (DMG macOS, installer Apro) **hanya ada di sini**.

## Memeriksa berkas yang diunduh

Setiap folder versi punya `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

Kalau ada `SHA256SUMS.txt.asc`, berkas itu ditandatangani kunci GPG aplikasinya di [`keys/`](keys/):

```bash
gpg --import keys/perlin-linux-signing.public.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
```

`UPDATE-SIGNATURES.txt` berisi tanda tangan Ed25519 yang dipakai Perlin dan VPN Connect di desktop
untuk memastikan installer yang mereka unduh sendiri memang asli sebelum dipasang. Isinya satu baris
per installer: `<target> <nama berkas> <tanda tangan base64>`, atas teks
`update-v1 <app> <versi> <target> <sha256> <ukuran>`.

## Rilis ini dibuat dari mana

Kode dan skripnya ada di repo `callout` (privat):
`.github/scripts/mirror-to-release-repo.sh` menyalin satu folder rilis ke sini, dan
`.github/scripts/publish-app-release.sh` menulis `latest.json` di bucket dan di sini.
Tidak ada kunci privat di repo ini.
