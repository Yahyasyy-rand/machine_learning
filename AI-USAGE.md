# Penggunaan AI

Dokumen ini menjelaskan bagaimana alat AI digunakan dalam pengerjaan Tugas Besar UTS Machine Learning. Pengerjaan dilakukan secara kolaboratif: AI digunakan sebagai asisten untuk berdiskusi, menyusun draf kode, dan menjelaskan hasil, sedangkan keputusan, eksekusi, dan verifikasi dilakukan oleh kelompok.

## Alat yang Digunakan
- **Claude** (Anthropic), melalui antarmuka chat, selama pengerjaan tugas (Desember 2026).

## Pembagian Peran

**Dikerjakan oleh kelompok:**
- Menentukan tema, memilih dataset dari beberapa opsi, dan memutuskan alur pengerjaan (Jupyter Notebook di komputer sendiri, repositori GitHub).
- Menyiapkan lingkungan kerja (Python, venv, Jupyter, git) dan menjalankan seluruh notebook dengan **Restart & Run All**. Semua output dan file di `hasil/` berasal dari eksekusi tersebut.
- Memverifikasi hasil: notebook yang dipecah dicocokkan dengan notebook awal (akurasi validasi silang dan data uji keempat model identik sampai empat desimal), serta data diperiksa terhadap versi awal.
- Memeriksa isi repositori dan dokumentasi, termasuk memperbarui `README.md`, lalu melakukan commit dan push sendiri.

**Dibantu oleh AI:**

| Bagian | Bentuk bantuan |
|---|---|
| Pemilihan dataset | Mencari dan menyarankan dataset yang memenuhi syarat (lebih dari 1.000 baris, minimal 5 kolom, memiliki paper rujukan) |
| Kode notebook | Menyusun draf kode EDA, preprocessing, perbandingan empat model, confusion matrix, kepentingan fitur, dan percobaan tanpa `Height` dan `Weight` |
| Struktur repositori | Menyarankan pemecahan notebook menjadi `01_eda`, `02_model`, `03_analisis` dan penyimpanan tabel serta grafik ke `hasil/` |
| Penjelasan dan dokumentasi | Menyusun draf teks Markdown notebook, `README.md`, dan `data/README.md`, yang kemudian dibaca dan disesuaikan oleh kelompok |
| Git dan GitHub | Panduan perintah dan pemecahan masalah error (Arch Linux dan Windows) |

## Catatan
- Kode dan teks dari AI telah dibaca dan dijalankan sebelum digunakan. Kelompok bertanggung jawab penuh atas isi repositori ini.
- Bagian lain yang dikerjakan tanpa AI: pembuatan laporan dataset yang sudah di dapatkan dan diolah, serta pembuatan slide.

**Nama dan NIM anggota kelompok:**
- Nama : Muhammad Yahya Ayyasy, NIM : 251552010054
- Nama : Rizwan Defriansyah, NIM : 251552010002
