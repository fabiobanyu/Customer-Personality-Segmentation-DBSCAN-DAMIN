# 🎯 Customer Segmentation Analysis using DBSCAN

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Sklearn%20|%20Pandas%20|%20Plotly-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview
Proyek ini bertujuan untuk melakukan segmentasi pelanggan (*Customer Segmentation*) menggunakan algoritma **Unsupervised Learning (DBSCAN)**. Analisis dilakukan pada dataset "Customer Personality Analysis" untuk mengelompokkan pelanggan berdasarkan perilaku belanja dan profil demografis mereka.

Fokus utama proyek ini adalah **mengoptimalkan** metode clustering referensi (Kaggle) agar mampu mendeteksi segmen pasar kecil (*niche market*) yang sebelumnya terabaikan, serta memvisualisasikan hasilnya dalam bentuk 3 Dimensi.

## 📂 Dataset Information
* **Dataset:** [Customer Personality Analysis (Kaggle)](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
* **Deskripsi:** Rekam jejak aktivitas pelanggan dari sistem CRM perusahaan ritel (2012-2014).
* **Atribut Kunci:**
    * `Income` & `Total_Spending`: Profil finansial.
    * `Age` (Year_Birth): Profil demografis.
    * `Recency`: Keaktifan transaksi terakhir.
    * `NumWebVisitsMonth`: Tingkat interaksi digital.

## 🛠️ Methodology & Improvements
Proyek ini melakukan perbaikan signifikan dibandingkan kode referensi awal untuk meningkatkan kualitas hasil segmentasi:

| Komponen | Kode Referensi (Original) | **Optimasi Proyek Ini** |
| :--- | :--- | :--- |
| **Handling Missing Value** | Menghapus data (*Dropping*) | **Imputasi Median** (Menyelamatkan data) |
| **Scaling** | Tidak spesifik | **StandardScaler** (Wajib untuk DBSCAN) |
| **Parameter DBSCAN** | `eps=0.726`, `min_samples=26` | **`eps=0.6`, `min_samples=5`** |
| **Sifat Model** | Konservatif (Hanya cari cluster besar) | **Eksploratif** (Mendeteksi cluster *niche*) |
| **Visualisasi** | 2D Scatterplot standar | **3D Interactive Plotly** |

## 📊 Key Results
Dengan parameter yang dioptimalkan (`eps=0.6`, `min_samples=5`), model berhasil mengidentifikasi struktur pelanggan yang kompleks:

![Visualisasi 3D Cluster](newplot.png)

1.  **Cluster Mayoritas (Cluster 0):** Segmen pelanggan utama dengan perilaku standar.
2.  **Cluster Niche (Cluster 1 - 20):** Puluhan kelompok kecil dengan perilaku spesifik yang sebelumnya dianggap *noise*.
3.  **Outlier/Noise (Cluster -1):** Kelompok pelanggan dengan perilaku ekstrem (Sultan/Unik) yang memerlukan pendekatan khusus.

> **Insight Visual 3D:**
> Meskipun beberapa anggota Cluster 0 terlihat berjauhan secara visual pada plot 3D, mereka tetap satu kelompok karena prinsip **Chain Reaction (Konektivitas Rantai)** DBSCAN, di mana titik-titik tersebut terhubung oleh "jembatan" pelanggan lain yang saling berdekatan.

## 🚀 How to Run
1.  Clone repository ini:
    ```bash
    git clone [https://github.com/fabiobanyu/TUGAS-DATA-MINING-Customer-Personality-Analysis-Segmentation-Using-DBSCAN-Clustering.git](https://github.com/fabiobanyu/TUGAS-DATA-MINING-Customer-Personality-Analysis-Segmentation-Using-DBSCAN-Clustering.git)
    ```
2.  Install library yang dibutuhkan:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn plotly
    ```
3.  Jalankan notebook `Tugas_14_Damin.ipynb` atau buka langsung di **Google Colab**.

## 👤 Author
**Fabio Banyu Cyto**
* Mahasiswa Data Mining (Kelas RC)
* NIM: 123450104

---
*Project ini diajukan untuk memenuhi Tugas Pertemuan 14 Mata Kuliah Data Mining.*
