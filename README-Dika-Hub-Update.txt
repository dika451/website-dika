DIKA-HUB — UPDATE 8 MATA KULIAH

Mata kuliah yang tersedia:
1. Analisis Design
2. Pemrograman Berbasis Platform
3. AIK 4
4. IMK
5. Metopen
6. Menpro
7. Teknologi AR/VR
8. AI Computing

CARA MENJALANKAN
1. Letakkan index (16).html dan config.js dalam folder yang sama.
2. Jalankan folder menggunakan VS Code Live Server atau python -m http.server 5500.
3. Buka http://localhost:5500.
4. Login sebagai pemilik untuk menambah/mengubah/menghapus materi dan tugas.
5. Pilih mata kuliah pada filter. Tambahkan materi atau tugas; setiap entri disimpan bersama mata kuliahnya.
6. Tombol Kumpulkan Tugas tersedia pada setiap tugas. Pengumpulan menyimpan file pada browser/perangkat yang digunakan.

SUPABASE
Jika memakai Supabase, jalankan supabase-migration-matakuliah.sql melalui SQL Editor agar tabel public.tugas memiliki kolom matakuliah.
Materi kustom tersimpan pada tabel materi_kustom sebagaimana sistem portal sebelumnya.

CATATAN PENGUMPULAN
Pengumpulan file pada versi ini disimpan lokal menggunakan IndexedDB browser, sedangkan informasi tugas dan materi mengikuti penyimpanan lokal/cloud portal. File pengumpulan tidak otomatis tersedia di perangkat lain. Sinkronisasi pengumpulan lintas perangkat membutuhkan tabel dan bucket Supabase khusus serta aturan akses yang sesuai.

DATA AWAL
Silabus dan tugas demo lama yang tidak sesuai dengan 8 mata kuliah telah dikosongkan. Tambahkan materi dan tugas sesuai kebutuhan masing-masing mata kuliah.
