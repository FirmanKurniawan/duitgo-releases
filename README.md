# DuitGo — unduhan aplikasi

Berkas jadi aplikasi **DuitGo** (pulsa, paket data, token PLN, dan tagihan). Repositori ini hanya berisi rilis;
kode sumber tidak dipublikasikan. Situs resmi: https://duitgo.com

| Platform | Berkas | Rilis |
| --- | --- | --- |
| Android (APK) | `duitgo-1.0.3-android.apk` | [android-v1.0.3](../../releases/tag/android-v1.0.3) |
| Windows 10/11 x64 (installer) | `duitgo-0.1.2-windows-x64-setup.exe` | [windows-v0.1.2](../../releases/tag/windows-v0.1.2) |

## Periksa berkas sebelum memasang

Bandingkan SHA-256 berkas yang Anda unduh dengan nilai di halaman rilis (`SHA256SUMS.txt`).
Di PowerShell: `Get-FileHash .\nama-berkas -Algorithm SHA256`.

APK Android ditandatangani kunci rilis DuitGo dengan sidik jari sertifikat SHA-256:
`75ed8161a9eb1d4b78dec1465200ccd813e28585edea1c874ad5a43f0d6dcd9e`. Pembaruan hanya diterima bila kuncinya sama.

## Petunjuk pemasangan

- **Windows:** jika SmartScreen menampilkan peringatan, pilih **Info lebih lanjut** lalu **Tetap jalankan**.
- **Android:** saat diminta, izinkan pemasangan dari peramban atau pengelola berkas yang Anda pakai.
- iPhone (iOS) menyusul.

DuitGo tidak pernah meminta kata sandi, OTP, atau PIN di luar aplikasi dan situs resmi.
