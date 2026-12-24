# Panduan Instalasi

## Sebelum memulai
Gunakan akun Google yang akan menjadi administrator utama. Buat spreadsheet baru khusus untuk pesantren. Jangan gunakan spreadsheet produksi pesantren lain.

## Memasang kode
1. Buka spreadsheet baru.
2. Pilih Extensions → Apps Script.
3. Pada editor Apps Script, buat file `Code.gs`, `Index.html`, `Scripts.html`, dan `Styles.html`.
4. Salin isi file yang sesuai dari folder `src/`.
5. Buka Project Settings dan sesuaikan zona waktu bila perlu.
6. Simpan semua file.

## Inisialisasi
1. Pilih fungsi `initializeSystem` di dropdown fungsi.
2. Klik Run.
3. Tinjau permintaan otorisasi Google Sheets, Drive, dan layanan yang digunakan aplikasi.
4. Izinkan hanya jika Anda memahami penggunaan izin tersebut.
5. Kembali ke spreadsheet dan pastikan tabel-tabel aplikasi sudah dibuat.
6. Lengkapi konfigurasi pesantren, program, kompleks, gedung, dan kamar.

`initializeSystem()` menyimpan email akun yang menjalankannya sebagai administrator pada Script Properties. Jalankan hanya sekali pada proyek dan spreadsheet baru. Jangan menjalankan fungsi setup pada database produksi yang sudah berisi data tanpa backup dan pemahaman perubahan skema.

## Deployment
Buat Web App deployment dari menu Deploy. Pilih Execute as dan Who has access sesuai kebijakan lembaga. Untuk membagikan viewer ke semua akun atau publik, pahami konsekuensi privasi dan uji akses menggunakan akun non-admin. Jangan pernah membagikan spreadsheet database.

## Uji coba sebelum produksi
Gunakan data fiktif. Uji tambah/edit santri, unggah dokumen, perubahan status, direktori viewer, denah kamar, ekspor, dan pembatasan akses. Hapus data uji sebelum penggunaan produksi.
