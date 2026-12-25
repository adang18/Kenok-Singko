# Ruang lingkup Kenok Singko

Kenok Singko adalah proyek web tim untuk cabang Software Development, Tech League 2026. [README](../README.md) memuat gambaran produk dan contoh perhitungan.

## Masalah yang akan diuji

Pemilik UMKM percetakan perlu mengubah instruksi bebas menjadi spesifikasi produksi. Dugaan awal tim adalah pemeriksaan dokumen, perhitungan harga, dan pengecekan antrean menyita waktu operator serta membuka peluang salah cetak. Tim belum mencatat hasil validasi lapangan di repositori ini.

**Pelanggan utama produk** adalah pemilik UMKM percetakan. Pemesan mengirim dokumen dan menyetujui penawaran. Operator memutuskan kelayakan produksi. Admin mengatur tarif, kapasitas, stok, jam buka, dan batas pesanan.

## Lima hasil yang dituju untuk versi lomba

1. Pemesan mengunggah PDF dan menjelaskan kebutuhan cetak. Sistem menanyakan detail yang kurang.
2. Pemesan melihat rincian harga dan opsi penghematan yang mematuhi batasan cetak.
3. Agen mengecek persediaan serta antrean dan menawarkan waktu lain jika perlu.
4. Operator melihat ringkasan dan riwayat pemeriksaan, lalu menyetujui, merevisi, atau menolak pesanan.
5. Setelah persetujuan yang sah, sistem mencatat faktur, alokasi kertas, dan tiket antrean. Operator mencetak secara manual.

Integrasi printer fisik, WhatsApp, dan pembayaran daring berada di luar cakupan awal.

## Validasi dan pengukuran

Tanyakan kepada operator bagaimana ia menangani pesanan terakhir yang harus direvisi, bagian yang memakan waktu, dan cara menentukan jam pengambilan. Catat proses dan kendalanya tanpa menyimpan identitas pelanggan.

Bandingkan pemrosesan manual dengan aplikasi menggunakan pesanan fiktif yang sama. Catat durasi sampai draf siap, jumlah koreksi spesifikasi, dan selisih harga terhadap tarif toko. Laporkan jumlah percobaan dan hasil aktual. Pisahkan angka simulasi dari hasil pengukuran.
