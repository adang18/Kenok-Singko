# Rancangan sistem

Status rancangan awal. Tim belum menetapkan kerangka aplikasi, versi, penyedia model, atau skema basis data. Pilihan dalam [README](../README.md) masih berupa usulan.

## Pembagian tanggung jawab

| Komponen | Tanggung jawab |
| --- | --- |
| Halaman pemesan | Unggah PDF, klarifikasi, lihat rincian, konfirmasi versi penawaran |
| Dasbor toko | Atur tarif dan kapasitas sesuai hak akses, tinjau draf, kelola antrean |
| Backend | Autentikasi, otorisasi, validasi PDF, perhitungan dan perubahan status |
| Agen AI | Tafsirkan permintaan, pilih fungsi yang diperlukan, jelaskan alternatif |
| Penyimpanan | Simpan PDF secara privat dan batasi akses berdasarkan pesanan |
| Basis data | Simpan penawaran berversi, persetujuan, tarif, stok, jadwal, faktur, tiket, dan catatan aksi |

## Alur persetujuan yang diusulkan

```mermaid
flowchart TD
    A[PDF dan instruksi] --> B{Data lengkap?}
    B -->|Belum| C[Klarifikasi pemesan]
    C --> B
    B -->|Ya| D[Hitung harga dan cari jadwal]
    D --> E[Konfirmasi penawaran oleh pemesan]
    E --> F{Keputusan operator}
    F -->|Revisi| D
    F -->|Tolak| G[Tutup tanpa produksi]
    F -->|Setuju| H{Versi, stok dan jadwal masih valid?}
    H -->|Tidak| D
    H -->|Ya| I[Catat faktur, alokasi dan tiket]
```

## Konsistensi data

- Kaitkan konfirmasi pemesan dan persetujuan operator dengan versi penawaran. Perubahan harga, spesifikasi, atau waktu pengambilan menghasilkan versi baru yang harus ditinjau kembali.
- Saat menerima persetujuan, backend memeriksa hak operator dan ketersediaan terbaru. Simpan faktur, alokasi stok, dan tiket dalam satu transaksi. Jika satu langkah gagal, batalkan seluruh perubahan transaksi.
- Cegah duplikasi dengan kunci unik untuk pesanan dan versi yang diproses. Permintaan berulang mengembalikan hasil yang sudah ada.
- Bila model tidak tersedia, simpan draf untuk dicoba kembali. Jangan menganggap pemeriksaan berhasil.

## Keputusan yang masih perlu dicatat

Tim perlu memilih teknologi, batas ukuran PDF, lama penyimpanan dokumen, tarif per sisi atau lembar, serta cara menghitung waktu penyelesaian. Setelah dipilih, sesuaikan struktur direktori, instruksi instalasi, dan pengujian di README.
