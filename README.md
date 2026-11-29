# SHIFT_TRACKER by Andar

> **Tactical Workforce & Shift Operations Telemetry Dashboard**  
> Ubah foto jadwal kerja cetak/spreadsheet menjadi dashboard monitoring shift personal interaktif secara lokal di browser menggunakan OCR.

## Fitur Utama
- **100% Client-Side Smart OCR (Tesseract.js)**: Ekstraksi teks, *grayscale & contrast threshold preprocessing* berbasis `<canvas>`, serta deteksi piksel sel berwarna merah (`MERAH / LIBUR`) langsung di browser tanpa mengunggah foto ke server mana pun.
- **Multi-User Profile Intelligence**: Mendeteksi seluruh nama karyawan dari satu foto jadwal dan membuat profil otomatis dengan fitur *Realtime Search* serta penyimpanan sesi di `localStorage` (`lastProfile`).
- **Live Shift Telemetry & Countdown**: Status kerja real-time (`ACTIVE`, `SPLIT BREAK`, `OFF DUTY`), jadwal shift berikutnya, dan hitung mundur detik-per-detik sesuai jam perangkat.
- **Interactive Monthly Calendar & Matrix Editor**: Kalender berkode warna (`Pagi`, `Siang`, `Split`, `Libur`), pencarian tanggal cepat (`1-31`), editor matriks sel per-karyawan dan per-tanggal, kalkulasi total jam kerja, serta persentase kehadiran.
- **Shift Reminder (Browser Notification)**: Pengingat jadwal shift lokal berbasis waktu perangkat sebelum jam masuk shift atau sesi kedua Split (`17:00`).
- **Low Confidence Verification & Import/Export**: Koreksi manual untuk karakter hasil OCR yang meragukan, ekspor ke JSON dan Excel (`.csv`), serta *backup/restore* database lokal.

## Konfigurasi Shift Default
| Kode | Shift | Jam Kerja | Keterangan Istirahat |
| :--- | :--- | :--- | :--- |
| **P** | Pagi | `08:00 - 16:00` | Istirahat makan 1 jam |
| **S** | Siang | `14:00 - 22:00` | Istirahat makan 30 menit |
| **SP** | Split | `10:00 - 14:00` & `17:00 - 22:00` | Istirahat 14:00 - 17:00, makan 30 menit, lembur 1 jam |
| **MERAH** | Libur | `OFF DUTY` | Hari libur terjadwal |

## Deployment (GitHub Pages)
Aplikasi ini berjalan sepenuhnya di sisi klien tanpa backend, Node.js, maupun database eksternal. Unggah `index.html`, `manifest.json`, `sw.js`, `README.md`, `LICENSE`, dan `.nojekyll` ke branch `main` lalu aktifkan GitHub Pages pada `/ (root)`.

---
**Author:** [Laurensius Andar (`andarmax`)](https://github.com/andarmax)