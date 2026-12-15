# Klasifikasi Tingkat Obesitas Berdasarkan Kebiasaan Makan dan Kondisi Fisik
Proyek UTS Machine Learning: klasifikasi multikelas (supervised learning) untuk memprediksi tujuh tingkat obesitas menggunakan Jupyter Notebook. djfyfeydfyfdefeyfdefyfdgdefjfgdfdjyfefdydhfjfdhfyfddfjydfjdefjdfjdgefdefkehdfjfdjhfdjfdfdefdefdehfdedfedfyfdkhefye

## Dataset
- **Nama:** Estimation of Obesity Levels Based on Eating Habits and Physical Condition
- **Sumber:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/544
- **File data:** https://archive.ics.uci.edu/static/public/544/data.csv (disimpan di `data/data.csv`)
- **Ukuran:** 2111 baris, 17 kolom (16 fitur dan 1 target `NObeyesdad`)
- **Catatan:** sekitar 77% data bersifat sintetis (SMOTE), sehingga performa pada data nyata dapat berbeda.

## Paper Rujukan
- Palechor, F. M., & De la Hoz Manotas, A. (2019). Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico. *Data in Brief*. DOI: https://doi.org/10.1016/j.dib.2019.104344 (tersedia di PMC: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6710633/)

## Model dan Hasil
Empat model dibandingkan dengan stratified 5-fold cross-validation, lalu diuji pada data uji (20%).

| Model | Akurasi CV | Akurasi Uji |
|---|---|---|
| Random Forest | 0,9371 | 0,9450 |
| Decision Tree | 0,9173 | 0,9330 |
| Logistic Regression | 0,8688 | 0,8971 |
| KNN | 0,8197 | 0,8278 |

Tanpa fitur Height dan Weight, akurasi uji turun menjadi 0,8469 (Random Forest) dan 0,7344 (Decision Tree).

## Struktur Repositori
- `01_eda.ipynb` : eksplorasi data (kualitas data, distribusi kelas, korelasi)
- `02_model.ipynb` : preprocessing, perbandingan model, dan laporan klasifikasi
- `03_analisis.ipynb` : confusion matrix, kepentingan fitur, dan analisis tanpa Height dan Weight
- `data/data.csv` : dataset
- `hasil/` : tabel (`.csv`) dan grafik (`.png`) hasil dari ketiga notebook
- `requirements.txt` : daftar pustaka

## Cara Menjalankan
Jalankan ketiga notebook secara berurutan (`01_eda` → `02_model` → `03_analisis`) dari folder utama repositori. Setiap notebook dapat dijalankan sendiri dengan **Kernel → Restart & Run All**.

**Windows (PowerShell):**
```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

**Linux / macOS:**
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```
