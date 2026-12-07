# Klasifikasi Tingkat Obesitas

Proyek UTS Machine Learning: klasifikasi multikelas tingkat obesitas berdasarkan kebiasaan makan dan kondisi fisik.

- **Dataset:** Estimation of Obesity Levels Based on Eating Habits and Physical Condition (UCI Machine Learning Repository, 2111 baris, 17 kolom)
- **Paper rujukan:** Palechor & De la Hoz Manotas (2019), *Data in Brief*, DOI 10.1016/j.dib.2019.104344
- **Model:** Decision Tree, Random Forest, KNN, dan Logistic Regression
- **Hasil terbaik:** Random Forest, akurasi data uji 0,9450

Catatan: sekitar 77% data bersifat sintetis (SMOTE), sehingga performa pada data nyata dapat berbeda.

## Cara menjalankan
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook obesitas.ipynb
```
