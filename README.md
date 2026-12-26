# HydraCheck: Klasifikasi Kelayakan Air Minum Berbasis Parameter Kualitas Air

Proyek Tugas Besar Kecerdasan Buatan / Pengenalan Pola dan Pembelajaran Mesin untuk mengklasifikasikan status kelayakan konsumsi air minum (*water potability*) berdasarkan 9 parameter fisika-kimia air menggunakan algoritma **K-Nearest Neighbors (k-NN)** dan **Gaussian Naïve Bayes**.

---

## Deskripsi Singkat
Pengujian kelayakan air minum secara manual di laboratorium membutuhkan waktu dan biaya yang relatif tinggi. **HydraCheck** menyediakan model klasifikasi otomatis sebagai alat bantu penyaringan awal (*preliminary screening*) berdasarkan sembilan parameter kualitas air (`ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, dan `Turbidity`) untuk memprediksi apakah sampel air **Layak Minum (`1`)** atau **Tidak Layak Minum (`0`)**.

---

## Struktur File Repository
* `HydraCheck_Classification.ipynb` — Notebook utama berisi proses pembersihan data (*data cleaning*), pembagian data latih-uji, standardisasi (*Z-score*), pencarian nilai *k* optimal (*5-Fold Cross Validation*), evaluasi model, serta simulasi input interaktif.
* `Perhitungan_Manual_HydraCheck_2.xlsx` — Lembar kerja perhitungan manual independen (*test oracle*) untuk memverifikasi kebenaran perhitungan jarak Euclidean, bobot k-NN, dan probabilitas posterior Gaussian Naïve Bayes.
* `water_potability.csv` — Dataset kualitas air (*Water Quality Dataset* oleh Aditya Kadiwal, Kaggle).
* `README.md` — Dokumentasi proyek dan panduan menjalankan program.

---

## Kebutuhan Library
Program dibangun menggunakan **Python 3** dengan pustaka berikut:
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scikit-learn`

Instalasi dependensi (jika dijalankan secara lokal):
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
