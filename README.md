# Rilis

Tempat unduhan resmi dan umum untuk aplikasi di repo `callout` dan `meet`: **Perlin**, **VPN Connect**,
**DVPN**, **MGC Config**, **Apro**, **Lonceng** dan **VCall**. Repo ini publik, jadi tautannya bisa dibuka siapa
saja tanpa akun GitHub.

Aplikasinya juga membaca repo ini sendiri saat mencari versi baru, sebagai tempat kedua setelah
bucket `app-releases` di Supabase. Dua tempat ini berisi berkas yang sama persis.

## Isinya

```
app-releases/<app>/latest.json          versi terbaru dan alamat tiap berkasnya
app-releases/<app>/<versi>/<berkas>     installer, APK, SHA256SUMS.txt dan tanda tangannya
keys/                                   kunci publik untuk memeriksa berkas yang diunduh
```

`<app>` salah satu dari `perlin`, `vpn-connect`, `dvpn`, `camera`, `apro`, `lonceng` dan `vcall`.

### Catatan Lonceng

`Lonceng-<versi>.apk` adalah riwayat notifikasi untuk Android 8.0 ke atas, satu APK untuk semua ponsel. Aplikasinya
tidak punya izin internet, jadi tidak mencari versi baru sendiri: unduh APK yang baru dari sini, lalu pasang di atas
yang lama.

Android 13 ke atas menahan akses notifikasi untuk aplikasi yang dipasang dari berkas APK. Kalau tidak bisa
dinyalakan: buka *Info aplikasi* Lonceng, ketuk titik tiga di kanan atas, lalu pilih *Izinkan setelan terbatas*.

Sidik jari sertifikatnya (SHA-256):
`06:19:49:2E:33:10:FD:F3:0A:45:84:F5:1C:6D:DF:6B:64:85:98:DE:AB:D6:37:84:D0:48:97:EA:8A:B4:7A:F4`.

### Catatan VCall

`VCall-<versi>.apk` ditandatangani kunci rilis VCall, jadi bisa langsung dipasang di Android.

`VCall-<versi>-ios-unsigned.ipa` dibuat tanpa tanda tangan, karena tanda tangan iPhone butuh akun
Apple Developer berbayar. Berkasnya sudah berisi aplikasi iPhone yang utuh dan siap dipakai, tapi
harus ditandatangani dulu sebelum bisa dipasang: lewat akun Apple Developer, atau lewat alat
sideload seperti AltStore dan Sideloadly yang menandatanganinya memakai Apple ID biasa.

## Hanya build terakhir

Repo ini hanya menyimpan **satu build terakhir tiap aplikasi**. Begitu versi baru terbit, folder
versi lama dibuang, dan seluruh riwayat repo diganti satu commit berisi persis isi yang sekarang.

Alasannya ukuran. Satu rilis sekitar 200 MB, dan git menyimpan tiap byte yang pernah masuk
selamanya. Kalau versi lama hanya dihapus lewat commit biasa, berkasnya tetap ada di riwayat:
repo bertambah 200 MB tiap rilis, dan sebentar saja sudah beberapa GB, melebihi ukuran yang
wajar untuk GitHub dan berat diklon. Dengan diganti satu commit, ukurannya tetap sekitar satu
rilis.

Akibatnya, dan kenapa itu tidak masalah di sini:

* **Alamat unduhan versi lama berhenti berlaku.** Aplikasi hanya membaca `latest.json` dan berkas
  versi terbaru, jadi tidak ada yang dicari aplikasi yang hilang.
* **Repo ini tidak punya riwayat.** Memang bukan tempat kode: ini tempat unduhan. Riwayat kode ada
  di repo `callout`.
* **Bucket Supabase tetap menyimpan salinannya sendiri**, dengan pembersihan versi lamanya
  sendiri, jadi versi sebelumnya masih bisa diunduh dari sana sampai ikut dibersihkan.

Yang mengerjakan: `.github/scripts/mirror-to-release-repo.sh` (membuang folder versi lama) lalu
`.github/scripts/publish-release-repo.sh` (mengganti riwayat jadi satu commit) di repo `callout`.

Alamat satu berkas, misalnya:

```
https://raw.githubusercontent.com/naidanamrep/release/main/app-releases/vpn-connect/0.1.0/VPN-Connect-0.1.0-windows-x64-setup.exe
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
