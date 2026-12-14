# Deskripsi Dataset

## Sumber
- **Nama:** Estimation of Obesity Levels Based on Eating Habits and Physical Condition
- **Repositori:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/544
- **File:** https://archive.ics.uci.edu/static/public/544/data.csv (disimpan di sini sebagai `data.csv`)
- **Paper:** Palechor, F. M., & De la Hoz Manotas, A. (2019). Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico. *Data in Brief*. DOI: https://doi.org/10.1016/j.dib.2019.104344
- **Lisensi:** mengikuti ketentuan yang tercantum pada halaman UCI di atas.

## Ringkasan
- **Jumlah baris:** 2111 (2087 setelah 24 baris duplikat dihapus pada notebook `02_model`)
- **Jumlah kolom:** 17 (16 fitur dan 1 target)
- **Nilai kosong:** tidak ada
- **Tugas:** klasifikasi multikelas dengan tujuh kelas
- **Catatan penting:** menurut paper rujukan, sekitar 77% data dibangkitkan secara sintetis (SMOTE) dan hanya sekitar 23% dikumpulkan langsung melalui survei. Beberapa kolom yang seharusnya bernilai bulat (misalnya `NCP` dan `CH2O`) karena itu berisi nilai pecahan. Hasil model perlu ditafsirkan dengan hati-hati.

## Deskripsi Kolom
Singkatan kolom mengikuti dataset asli. Arti kolom mengacu pada paper rujukan.

| Kolom | Tipe | Keterangan |
|---|---|---|
| `Gender` | Kategorikal | Jenis kelamin (Female / Male) |
| `Age` | Numerik | Usia (pada data: 14–61 tahun) |
| `Height` | Numerik | Tinggi badan dalam meter (1,45–1,98) |
| `Weight` | Numerik | Berat badan dalam kg (39–173) |
| `family_history_with_overweight` | Kategorikal | Riwayat keluarga dengan kelebihan berat badan (yes / no) |
| `FAVC` | Kategorikal | Sering mengonsumsi makanan tinggi kalori (yes / no) |
| `FCVC` | Numerik | Frekuensi konsumsi sayuran (skala 1–3) |
| `NCP` | Numerik | Jumlah makan utama per hari (1–4) |
| `CAEC` | Kategorikal | Kebiasaan makan di antara waktu makan utama (no / Sometimes / Frequently / Always) |
| `SMOKE` | Kategorikal | Merokok (yes / no) |
| `CH2O` | Numerik | Konsumsi air harian (skala 1–3) |
| `SCC` | Kategorikal | Memantau asupan kalori (yes / no) |
| `FAF` | Numerik | Frekuensi aktivitas fisik (skala 0–3) |
| `TUE` | Numerik | Waktu penggunaan perangkat teknologi (skala 0–2) |
| `CALC` | Kategorikal | Konsumsi alkohol (no / Sometimes / Frequently / Always) |
| `MTRANS` | Kategorikal | Moda transportasi yang biasa digunakan (Public_Transportation, Walking, Automobile, Motorbike, Bike) |
| `NObeyesdad` | **Target** | Tingkat obesitas (tujuh kelas, lihat di bawah) |

## Kelas Target (`NObeyesdad`)
`Insufficient_Weight`, `Normal_Weight`, `Overweight_Level_I`, `Overweight_Level_II`, `Obesity_Type_I`, `Obesity_Type_II`, `Obesity_Type_III`.

Menurut paper rujukan, label ditentukan berdasarkan indeks massa tubuh (IMT = berat ÷ tinggi²). Karena itu fitur `Height` dan `Weight` sangat dominan dalam klasifikasi (lihat `03_analisis.ipynb`).
