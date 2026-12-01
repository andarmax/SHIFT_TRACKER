# SHIFT_TRACKER by Andar

> **Tactical Workforce & Shift Operations Telemetry Dashboard**  
> Ubah foto jadwal kerja cetak/spreadsheet menjadi dashboard monitoring shift personal interaktif secara lokal di browser menggunakan OCR.

## Fitur Utama
- **Client-Side OCR (Tesseract.js)**: Gambar diproses di browser tanpa diunggah ke server. Hasil pembacaan yang tidak pasti masuk ke panel validasi; layout tabel yang tidak dikenali perlu diperiksa manual.
- **Multi-Profile Schedule**: Profil jadwal dapat dicari dan dipilih. Data utama disimpan di IndexedDB; localStorage hanya dipakai untuk migrasi data lama atau fallback jika IndexedDB tidak tersedia.
- **Live Shift Telemetry & Countdown**: Status kerja real-time (`ACTIVE`, `SPLIT BREAK`, `OFF DUTY`), jadwal shift berikutnya, dan hitung mundur detik-per-detik sesuai jam perangkat.
- **Interactive Monthly Calendar & Analytics**: Kalender berkode warna (`Pagi`, `Siang`, `Split`, `Libur`), pencarian tanggal, inspeksi jadwal, analitik bulanan, dan riwayat yang dapat difilter serta diurutkan.
- **Validation & Data Tools**: Koreksi hasil OCR yang meragukan, ekspor JSON/CSV, backup/restore tervalidasi, reset ke data default, dan import foto jadwal.

Tesseract.js dan data bahasa dimuat dari CDN. OCR **memerlukan koneksi pada pemakaian pertama**; penggunaan OCR offline penuh belum diverifikasi.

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