# MyIDM LifeTime Activation (IAS Custom Edition)

[![GitHub License](https://img.shields.io/github/license/Sw4CyEx/MyIDM-LifeTime-Activation?color=blue)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Sw4CyEx/MyIDM-LifeTime-Activation)](https://github.com/Sw4CyEx/MyIDM-LifeTime-Activation/stargazers)
[![Supported OS](https://img.shields.io/badge/OS-Windows%207%20%2F%208%20%2F%2010%20%2F%2011-brightgreen)](#)

Sebuah skrip otomatisasi berbasis Windows Batch & PowerShell kustom berbasis proyek open-source *IDM Activation Script* (IAS). Skrip ini dimodifikasi khusus untuk mempermudah manajemen siklus trial dan pembersihan berkas registri pengunci Internet Download Manager secara instan dan mandiri, bebas dari tautan mati (*404 Not Found*).

---

## ✨ Fitur Utama
* **Freeze Trial (Sangat Direkomendasikan):** Mengunci masa uji coba 30 hari secara permanen (Lifetime Extension) tanpa risiko terdeteksi *fake serial* oleh server pusat.
* **Reset Activation / Trial:** Membersihkan seluruh riwayat instalasi lama, registri acak (*randomized CLSID*), dan stempel waktu (*timestamp*) jika IDM Anda mengalami eror *"Registry keys damaged"*.
* **Safe Clean Setup:** Menginisialisasi ulang penataan registri dasar yang bersih agar IDM mendeteksi sistem sebagai instalasi segar pertama kali.
* **Tanpa Unduhan Tambahan:** Berjalan langsung mengeksekusi logika dari memori lokal sementara tanpa meninggalkan file sampah (.exe/.cmd) di komputer Anda.

---

## 🚀 Cara Penggunaan (Instan via PowerShell)

Anda tidak perlu mengunduh repositori ini secara manual. Cukup buka konsol Windows Anda dan jalankan perintah sekali klik di bawah ini:

### Langkah-langkah:
1. Klik kanan tombol **Start** Windows, lalu pilih **Terminal (Admin)** atau **PowerShell (Admin)**.
2. Salin (*copy*) seluruh kode satu baris berikut, tempel (*paste*) ke dalam jendela PowerShell, lalu tekan **Enter**:

```powershell
irm https://raw.githubusercontent.com/Sw4CyEx/MyIDM-LifeTime-Activation/main/IAS.cmd | set-content "$env:TEMP\ias.cmd"; & "$env:TEMP\ias.cmd"; remove-item "$env:TEMP\ias.cmd" -force
