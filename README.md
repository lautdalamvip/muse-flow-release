# MuseFlow Releases

Repositori publik khusus rilis biner & auto-update untuk **MuseFlow** (Windows & Android).

## Unduhan

Buka halaman [Releases](https://github.com/lautdalamvip/muse-flow-release/releases/latest) untuk mengunduh versi terbaru:

- **Windows Installer:** `MuseFlow-Setup-<versi>.exe`
- **Windows Portable Archive:** `MuseFlow-<versi>-win.zip` (ekstrak & jalankan `MuseFlow.exe` tanpa installer)
- **Checksum:** `SHA256SUMS.txt`

## Verifikasi Integritas (PowerShell)

```powershell
Get-FileHash -Algorithm SHA256 .\MuseFlow-Setup-<versi>.exe
```

Bandingkan hasilnya dengan `SHA256SUMS.txt`.

> Catatan: Installer Windows belum ditandatangani (*unsigned*), sehingga Windows SmartScreen atau antivirus mungkin menampilkan peringatan saat pertama kali dijalankan.
