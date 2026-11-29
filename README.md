# SHIFT_TRACKER by Andar

> **Tactical Workforce & Shift Operations Telemetry Dashboard**  
> Ubah foto jadwal kerja cetak/spreadsheet menjadi dashboard monitoring shift personal interaktif secara lokal di browser menggunakan OCR.

## Fitur Utama
- **100% Client-Side Smart OCR (Tesseract.js)**: Ekstraksi teks dan deteksi otomatis sel berwarna merah (`MERAH / LIBUR`) langsung di perangkat tanpa mengunggah foto ke server mana pun.
- **Multi-User Profile Intelligence**: Mendeteksi seluruh nama karyawan dari satu foto jadwal dan membuat profil otomatis dengan fitur *Realtime Search* serta penyimpanan sesi di `localStorage`.
- **Live Shift Telemetry & Countdown**: Status kerja real-time (`ACTIVE`, `SPLIT BREAK`, `OFF DUTY`), jadwal shift berikutnya, dan hitung mundur detik-per-detik sesuai jam perangkat.
- **Interactive Monthly Calendar & Analytics**: Kalender berkode warna (`Pagi`, `Siang`, `Split`, `Libur`), pencarian tanggal cepat (`1–31`), kalkulasi total jam kerja, serta persentase kehadiran.
- **Low Confidence Verification & Matrix Editor**: Koreksi manual untuk karakter hasil OCR yang meragukan sebelum disimpan.
- **Import / Export & Backup**: Ekspor jadwal ke format JSON dan Excel (`.csv`), serta *backup/restore* database lokal.

## Konfigurasi Shift Default
| Kode | Shift | Jam Kerja | Keterangan Istirahat |
| :--- | :--- | :--- | :--- |
| **P** | Pagi | `08:00 - 16:00` | Istirahat makan 1 jam |
| **S** | Siang | `14:00 - 22:00` | Istirahat makan 30 menit |
| **SP** | Split | `10:00 - 14:00` & `17:00 - 22:00` | Istirahat 14:00–17:00, makan 30 menit, lembur 1 jam |
| **MERAH** | Libur | `OFF DUTY` | Hari libur terjadwal |

## Deployment (GitHub Pages)
Aplikasi ini tidak memerlukan backend, Node.js, maupun database eksternal. Cukup buka `index.html` secara lokal atau aktifkan GitHub Pages pada branch `main`.

---
**Author:** [Laurensius Andar (`andarmax`)](https://github.com/andarmax)
