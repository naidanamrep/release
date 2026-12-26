# Kunci publik

Kunci untuk memeriksa berkas yang Anda unduh dari repo ini. Semuanya publik; tidak ada kunci privat
di sini dan tidak pernah boleh ada.

| Berkas | Untuk apa |
|---|---|
| `<app>-linux-signing.public.asc` | Kunci GPG yang menandatangani `SHA256SUMS.txt.asc` di folder rilis. |
| `<app>-codesign.cer` | Sertifikat penandatangan `.exe` Windows. Self-signed, jadi SmartScreen tetap memperingatkan kecuali sertifikat ini dipasang sebagai tepercaya. |
| `<app>-desktop-update.public.pem` | Kunci Ed25519 yang menandatangani `UPDATE-SIGNATURES.txt`. Perlin, VPN Connect dan Apro di desktop membawa kunci ini di dalam aplikasinya dan menolak memasang installer yang tanda tangannya tidak cocok. |
| `perlin-desktop-update.old-public.pem` | Kunci pembaruan Perlin yang lama, untuk memeriksa `UPDATE-SIGNATURES.txt` Perlin 1.3.0 ke bawah. Sejak 0.1.1 Perlin ditandatangani kunci baru di `perlin-desktop-update.public.pem`. |

## Memeriksa SHA256SUMS.txt

```bash
gpg --import keys/perlin-linux-signing.public.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```

## Memeriksa satu baris UPDATE-SIGNATURES.txt

Barisnya `<target> <nama berkas> <tanda tangan base64>`, atas teks
`update-v1 <app> <versi> <target> <sha256> <ukuran>` tanpa baris baru di akhir:

```bash
printf 'update-v1 perlin 1.3.0 windows %s %s' "$(sha256sum Perlin-1.3.0-windows.exe | cut -d' ' -f1)" \
  "$(wc -c < Perlin-1.3.0-windows.exe)" > msg
awk '$1=="windows"{print $3}' UPDATE-SIGNATURES.txt | base64 -d > sig
openssl pkeyutl -verify -rawin -pubin -inkey keys/perlin-desktop-update.public.pem -in msg -sigfile sig
```

## Sidik jari GPG

| Aplikasi | Sidik jari |
|---|---|
| apro | `CE54E0166E82EE57958B612BE6E12D570209B7D3` |
| camera | `E7849001DF0D0EFA22C144B066CB2E632DEC54A0` |
| dvpn | `4E18CD75D57419DA2B21306DB37A09C9E57126F3` |
| perlin | `620939EA1E9B051CB5068A031FDD8755D4CE8459` |
| vpn-connect | `75B9F1F6105CE681DC4AB9BA355BAC0641D842B0` |
