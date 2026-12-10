SECOND BRAIN PWA — PETUNJUK PEMASANGAN

ISI
- index.html, styles.css, app.js: aplikasi
- manifest.json: identitas PWA
- sw.js: dukungan offline
- icons/: ikon aplikasi dan logo teknologi otak SECOND BRAIN

CARA MENJALANKAN / MEMASANG
1. Ekstrak seluruh isi ZIP.
2. Unggah semua file dan folder ke repository GitHub, pada branch dan folder publikasi yang digunakan GitHub Pages.
3. Aktifkan GitHub Pages dari Settings > Pages, pilih branch dan folder yang benar.
4. Tunggu sampai situs HTTPS GitHub Pages aktif.
5. Buka alamat situs tersebut dari Chrome Android.
6. Gunakan PIN 6 digit saat pertama kali membuka.
7. Pilih menu browser > Tambahkan ke layar utama / Install app.

CATATAN PENTING
- PWA membutuhkan HTTPS (GitHub Pages menyediakan HTTPS) atau localhost agar Service Worker aktif.
- Data disimpan di browser/perangkat menggunakan IndexedDB. Jangan hapus data situs/browser jika ingin mempertahankan koleksi.
- Backup secara berkala melalui Pengaturan > Buat backup. File backup berisi catatan dan lampiran.
- Restore akan menambahkan atau mengganti item dengan ID yang sama; buat backup terbaru sebelum pemulihan.
- PIN adalah gerbang akses lokal, bukan enkripsi menyeluruh atas data.
- Foto/video/dokumen disalin ke penyimpanan browser. Kapasitas tergantung browser dan ruang perangkat.
- Untuk pindah perangkat, buat backup di perangkat lama lalu Restore di perangkat baru.
- Versi ini adalah PWA awal. Pengujian pada perangkat Android nyata tetap diperlukan.
