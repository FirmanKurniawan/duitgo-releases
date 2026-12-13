# DuitGo — unduhan aplikasi

Berkas jadi aplikasi **DuitGo** (pulsa, paket data, token PLN, dan tagihan). Repositori ini hanya berisi rilis;
kode sumber tidak dipublikasikan. Situs resmi: https://duitgo.com

| Platform | Berkas | Rilis |
| --- | --- | --- |
| Android (APK) | `duitgo-1.0.0-android.apk` | [android-v1.0.0](../../releases/tag/android-v1.0.0) |
| Windows 10/11 x64 (installer) | `duitgo-0.1.0-windows-x64-setup.exe` | [windows-v0.1.0](../../releases/tag/windows-v0.1.0) |

## Periksa berkas sebelum memasang

Bandingkan SHA-256 berkas yang Anda unduh dengan nilai di halaman rilis (`SHA256SUMS.txt`).
Di PowerShell: `Get-FileHash .\nama-berkas -Algorithm SHA256`.

APK Android ditandatangani kunci rilis DuitGo dengan sidik jari sertifikat SHA-256:
`75ed8161a9eb1d4b78dec1465200ccd813e28585edea1c874ad5a43f0d6dcd9e`. Pembaruan hanya diterima bila kuncinya sama.

## Status

- Aplikasi ini **versi awal**. Sampai layanan API untuk aplikasi dibuka, aplikasi berjalan dalam **Mode Demo**
  (data contoh, tidak memproses transaksi nyata).
- Installer Windows **belum bertanda tangan kode**, jadi Windows SmartScreen akan menampilkan peringatan.
- Android: izinkan "pasang dari sumber ini" untuk peramban atau pengelola berkas yang Anda pakai.
- iPhone (iOS) belum tersedia.

DuitGo tidak pernah meminta kata sandi, OTP, atau PIN di luar aplikasi dan situs resmi.
