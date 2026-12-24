# Sistem Informasi Manajemen Santri (SIM Santri)

Aplikasi pengelolaan data santri berbasis Google Apps Script dan Google Sheets. Edisi ini digeneralisasi agar dapat dipasang secara mandiri oleh berbagai pondok pesantren.

## Fitur utama
- Dashboard ringkasan data santri.
- Data santri, keluarga/wali, akademik, dan kepesantrenan.
- Nomor induk santri dimasukkan sesuai ketentuan masing-masing lembaga.
- Pengelolaan kompleks, gedung, kamar, dan kapasitas.
- Direktori santri untuk pengurus.
- Tautan viewer terpisah untuk pengurus dan pengasuh.
- Rekam keaktifan berkala dan monitoring.
- Perubahan status santri dan arsip alumni.
- Unggah satu berkas gabungan per santri.
- Ekspor direktori dan denah hunian.

## Teknologi dan prasyarat
- Google Account milik lembaga.
- Google Sheets sebagai database.
- Google Apps Script sebagai aplikasi web.
- Google Drive untuk penyimpanan dokumen.
- Browser modern.

## Instalasi ringkas
1. Buat Google Spreadsheet baru khusus untuk lembaga.
2. Dari spreadsheet tersebut pilih Extensions → Apps Script.
3. Tambahkan file `Code.gs`, `Index.html`, `Scripts.html`, dan `Styles.html` sesuai nama.
4. Salin isi file dari folder `src` ke editor Apps Script.
5. Pastikan `appsscript.json` menggunakan runtime V8 dan zona waktu yang sesuai.
6. Simpan proyek.
7. Jalankan fungsi `initializeSystem()` satu kali dari editor Apps Script menggunakan akun Google administrator lembaga. Tinjau dan berikan izin yang diminta.
8. Kembali ke spreadsheet. Periksa sheet yang dibuat. Isi identitas lembaga dan konfigurasi kompleks/program/kamar sesuai struktur pesantren.
9. Deploy → New deployment → Web app. Untuk penggunaan admin, pilih Execute as: User accessing the web app atau kebijakan yang sesuai kebutuhan lembaga. Atur akses dengan prinsip least privilege.
10. Buat deployment viewer terpisah bila lembaga ingin membagikan tautan baca. Ikuti pengaturan akses organisasi/akun yang berlaku dan uji dengan akun non-admin.

## Penting: isolasi data
Setiap pesantren wajib membuat spreadsheet, proyek Apps Script, folder dokumen Drive, Script Properties, dan deployment sendiri. Jangan menghubungkan beberapa pesantren ke satu spreadsheet. Jangan mengunggah data santri, dokumen, URL deployment privat, Script ID, token viewer, atau file `.clasp.json` ke repositori publik.

## Konfigurasi administrator
Saat `initializeSystem()` dijalankan, email akun Google yang menjalankannya disimpan sebagai `ADMIN_EMAIL` pada Script Properties. Untuk mengganti administrator secara sengaja, jalankan `setAdministratorEmail('alamat@email')` dari editor sebagai pemilik proyek.

## Catatan konfigurasi awal
- Sheet master program, kompleks, gedung, dan kamar sengaja tidak diisi contoh data spesifik. Isi dari aplikasi sesuai kondisi lembaga.
- `NOMOR_INDUK` adalah data yang mengikuti kebijakan lembaga. Aplikasi tidak memaksakan format nomor induk tertentu.
- Rekam monitoring hanya tersedia untuk periode yang sudah diinput. Aplikasi tidak membuat data historis secara otomatis.
- Integrasi EMIS atau platform eksternal lain tidak otomatis aktif. Integrasi membutuhkan spesifikasi API resmi, kredensial yang sah, dan persetujuan lembaga.

## Keamanan dan privasi
Aplikasi memproses data pribadi santri dan keluarga. Lembaga yang memasang bertanggung jawab atas dasar pemrosesan, pemberitahuan privasi, pengaturan akses, retensi, backup, dan penanganan insiden sesuai peraturan yang berlaku, termasuk UU Perlindungan Data Pribadi Indonesia. Batasi akses spreadsheet dan folder dokumen. Jangan membagikan spreadsheet database kepada pengurus viewer. Uji akses viewer dengan akun yang tidak memiliki hak admin sebelum digunakan.

## Batasan
Rilis ini merupakan generalisasi awal dari aplikasi yang dikembangkan untuk satu pesantren. Lakukan pengujian menyeluruh di spreadsheet uji sebelum digunakan untuk data produksi. Fitur integrasi eksternal, migrasi data, dan autentikasi multi-peran lanjutan memerlukan konfigurasi atau pengembangan tambahan.

## Kontribusi
Silakan buat issue atau pull request dengan uraian perubahan, langkah reproduksi, dan hasil pengujian. Jangan sertakan data pribadi santri pada issue, screenshot, atau contoh dataset.

Panduan instalasi rinci: [`docs/INSTALASI.md`](docs/INSTALASI.md).
