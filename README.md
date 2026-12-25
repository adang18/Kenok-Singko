# Kenok Singko

**Asisten pemrosesan pesanan untuk UMKM percetakan** · Tech League 2026 · Software Development

Kenok Singko dirancang untuk mengubah instruksi cetak sehari-hari menjadi tiket produksi yang bisa diperiksa operator. Agen AI akan memeriksa dokumen, mencari jadwal yang tersedia, dan menyiapkan rincian biaya berdasarkan tarif toko.

> **Status proyek — tahap perancangan.** Repositori ini berisi dokumentasi awal dan lisensi. Aplikasi belum bisa dijalankan. Fitur dan teknologi di bawah ini merupakan rencana pengembangan.

## Panduan tim

Mulai dari [AGENTS.md](AGENTS.md), [progres terakhir](docs/PROGRESS.md), dan [daftar tugas](docs/TASKS.md). Untuk memahami produk, baca [ruang lingkup](docs/PROJECT.md), [arsitektur](docs/ARCHITECTURE.md), dan [skenario uji agen AI](docs/AI_AGENT.md).

## Contoh pesanan

> “Bang, cetak semua halaman, A4 hitam putih, satu sisi, 5 rangkap. Bisa diambil jam 1 siang?”

Misalkan pelanggan mengunggah PDF 100 halaman pada pukul 11.00. Toko mengenakan tarif Rp300 per sisi dengan kapasitas 300 sisi per jam.

| Pemeriksaan | Hasil simulasi |
| --- | --- |
| Kebutuhan kertas | 100 halaman × 5 rangkap = 500 lembar A4 |
| Biaya cetak | 500 sisi × Rp300 = Rp150.000 |
| Waktu cetak | 1 jam 40 menit |
| Antrean dan penyelesaian | Tambahan 40 menit |
| Perkiraan selesai | 13.20 |

Karena pesanan belum selesai pukul 13.00, agen menawarkan waktu pengambilan pukul 13.30. Pelanggan mengonfirmasi perubahan, lalu operator memeriksa pesanan. Jika operator menolak, stok dan antrean tetap sama.

## Fitur utama yang direncanakan

1. **Pemeriksaan PDF dan instruksi.** Cocokkan rentang halaman, jumlah rangkap, ukuran kertas, dan mode warna. Minta klarifikasi jika informasi kurang atau bertentangan.
2. **Perhitungan biaya.** Gunakan tarif toko untuk membandingkan opsi cetak yang sesuai dengan anggaran dan syarat pelanggan.
3. **Penjadwalan produksi.** Periksa jam buka, kapasitas, stok, dan antrean sebelum menawarkan waktu pengambilan.
4. **Persetujuan operator.** Tampilkan spesifikasi, biaya, jadwal, dan riwayat pemeriksaan agen. Perubahan harga, spesifikasi, atau jadwal perlu dikonfirmasi ulang oleh pelanggan.
5. **Pembuatan tiket produksi.** Setelah persetujuan, periksa kembali ketersediaan stok dan jadwal, lalu buat faktur, alokasikan kertas, dan masukkan tiket ke antrean. Operator menjalankan printer secara manual.

## Cara kerja agen AI

Agen memilih fungsi sesuai hasil pemeriksaan sebelumnya. Backend menghitung harga, memeriksa hak akses, dan memastikan persetujuan berlaku untuk versi pesanan yang sedang diproses.

| Kondisi | Fungsi yang direncanakan | Tindakan |
| --- | --- | --- |
| Dokumen diterima | `analyzeDocument()` | Periksa jumlah halaman dan validitas PDF. |
| Instruksi lengkap | `getPrintingRates()`, `calculateCost()` | Hitung rincian biaya dari tarif toko. |
| Spesifikasi diketahui | `checkInventory()`, `checkProductionQueue()` | Periksa bahan dan waktu produksi. |
| Jadwal tidak tersedia | `findAlternativeSchedule()` | Tawarkan waktu lain dan tunggu konfirmasi. |
| Pelanggan setuju | `createDraftOrder()`, `requestOperatorApproval()` | Simpan draf dan tunggu keputusan operator. |
| Operator menyetujui versi terakhir | `generateInvoice()`, `createProductionTicket()` | Catat pesanan satu kali, termasuk jika permintaan terkirim ulang. |

## Rencana teknologi dan struktur proyek

| Komponen | Pilihan awal |
| --- | --- |
| Antarmuka | Vue 3, Inertia.js, Tailwind CSS |
| Backend dan basis data | Laravel dan MySQL |
| Agen AI | Gemini API dengan pemanggilan fungsi (*function calling*) |

Tim berencana menempatkan agen di `app/Agents/`, logika harga dan jadwal di `app/Services/`, halaman pelanggan dan operator di `resources/js/Pages/`, serta pengujian alur pesanan di `tests/Feature/`.

## Prasyarat

Saat ini hanya Git yang diperlukan untuk mengambil repositori. Versi PHP, Composer, Node.js, dan MySQL akan ditetapkan saat kerangka aplikasi ditambahkan.

## Memulai dan berkontribusi

```bash
git clone https://github.com/adang18/Kenok-Singko.git
cd Kenok-Singko
git switch -c feature/order-validation
```

Gunakan nama cabang yang sesuai dengan tugas. Setelah menyimpan perubahan dalam commit, jalankan `git push -u origin HEAD` dan buka *pull request* ke `main`. Sertakan cara menguji perubahan agar rekan tim dapat meninjaunya.

## Variabel lingkungan

Belum ada konfigurasi yang diperlukan. Rencana konfigurasi mencakup `APP_KEY`, `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, dan `GEMINI_API_KEY`.

Simpan rahasia di lingkungan server atau berkas lokal `.env`. Tambahkan `.env` ke `.gitignore` sebelum mengunggah kode. Gunakan nilai contoh tanpa kredensial asli di `.env.example`.

## Demo dan akun uji

Tautan aplikasi dan akun demo belum tersedia. Gunakan PDF fiktif untuk pengujian. Jangan unggah dokumen pelanggan ke repositori publik.

## Lisensi dan atribusi

Proyek ini menggunakan [Lisensi MIT](LICENSE). Daftar dependensi dan lisensinya akan dilengkapi setelah integrasi. ChatGPT digunakan untuk membantu pengembangan ide dan penyusunan dokumentasi awal.
