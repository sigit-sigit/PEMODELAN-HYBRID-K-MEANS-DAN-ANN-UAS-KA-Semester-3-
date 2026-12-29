# Pemodelan Hybrid K-Means Clustering dan Artificial Neural Network (ANN) untuk Klasifikasi Dinamika Fase Makroekonomi serta Proyeksi Transisi Negara Berkembang Menuju Negara Maju

**Proyek Akhir Mata Kuliah Kecerdasan Artifisial — Semester Gasal 2026/2027 (Semester 3)**  
**Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya**

---

## Identitas Tim (Kelompok 10)

| No. | Nama Lengkap | NIM | Peran Utama |
| :-: | :--- | :--- | :--- |
| 1 | **Anugerah Sigit Hadinata** | `25031554032` | Akuisisi & filter dataset GMD 20 negara, EDA, pra-pemrosesan anti-kebocoran, rekayasa 18 fitur, penentuan `k` optimal K-Means, validasi Bank Dunia, matriks transisi |
| 2 | **Athallah Putra Ramadhani Singgih** | `25031554067` | Arsitektur *hybrid* (K-Means + ANN), pipeline imputer & scaler, *tuning* `GridSearchCV` temporal *expanding window* (ANN, KNN, Naive Bayes), evaluasi & *Permutation Importance* |
| 3 | **Ignatius Geovand Taolin** | `25031554151` | Rumusan ide & literatur, diagram alir, eksperimen proyeksi transisi lintas waktu horizon `t+5` (2025–2029), sintesis pembahasan, video pemaparan, & finalisasi dokumen |

**Dosen Pengampu:** Dr. Heri Purnawan, S.Si., M.Si.

---

## Ringkasan Proyek

Proyek ini membangun kerangka pemodelan ***hybrid* (Unsupervised + Supervised)** yang menggabungkan **K-Means Clustering** dan **Artificial Neural Network (MLPClassifier)** pada data panel **20 negara** dari *Global Macro Database (GMD)* periode **1970–2024** (`1.100` observasi, `162` kolom; `1.060` observasi valid pasca-*rolling mean* 5 tahun):

1. **Tahap 1 — K-Means Clustering (`k = 3`):**  
   Membentuk 3 fase makroekonomi secara *data-driven* pada data latih (`≤ 2009`) menggunakan `rel` (kesenjangan logaritmik PDB riil per kapita terhadap AS) dan `infl5` (rata-rata bergulir 5 tahun inflasi ter-*winsorize*):
   - **Fase 0 — Berkembang** (`450` observasi)
   - **Fase 1 — Rentan / Inflasi Tinggi** (`90` observasi)
   - **Fase 2 — Maju / Konvergen** (`520` observasi)  
   Evaluasi klaster terbaik pada `k = 3` (**Silhouette Score = 0,569**, **Davies-Bouldin Index = 0,588**), selaras 100% dengan kategori *High Income* (`10/10` → Fase 2) dan *Lower Middle Income* (`3/3` → Fase 0) Bank Dunia tahun 2024.

2. **Tahap 2 — Klasifikasi Kondisi Berjalan (`t`) Anti-Kebocoran:**  
   Menggunakan **16 fitur struktural** (tanpa `rel` dan `infl5`) dengan *pipeline* `SimpleImputer(median)` → `StandardScaler` → `Classifier` dan validasi silang temporal *expanding window* (`2010–2024`, `N = 300`):

   | Model | Hiperparameter Terbaik (CV) | Accuracy | Balanced Accuracy | F1-Macro | F1-Weighted |
   | :--- | :--- | :---: | :---: | :---: | :---: |
   | Baseline (Kelas Mayoritas) | — | 0,610 | 0,333 | 0,253 | 0,462 |
   | Gaussian Naive Bayes | `var_smoothing = 0.1` | 0,680 | 0,396 | 0,376 | 0,613 |
   | K-Nearest Neighbors (KNN) | `n_neighbors = 5, weights = distance` | 0,827 | 0,557 | 0,552 | 0,830 |
   | **ANN (MLPClassifier)** | **`hidden_layer_sizes = (32,), alpha = 0.1`** | **0,810** | **0,718** | **0,761** | **0,812** |

   Lima determinan struktural paling berpengaruh berdasarkan *Permutation Importance*: `lpop` (0,285), `unemp` (0,244), `CA_GDP` (0,241), `govrev_GDP` (0,240), dan `govexp_GDP` (0,223).

3. **Tahap 3 — Proyeksi Transisi Lintas Waktu Horizon `t+5` (2025–2029):**  
   Target digeser 5 tahun ke depan (`X(t) + C(t) → C(t+5)`) dengan data latih `tahun_target ≤ 2009` (`660` baris) dan data uji `2010–2024` (`300` baris), mencapai **Accuracy = 0,910**, **Balanced Accuracy = 0,610**, dan **F1-Macro = 0,606**. Dari data aktual 2024, Malaysia (`99,9%`) dan Tiongkok (`88,9%`) memiliki peluang tertinggi bertahan pada Fase 2, Meksiko mencatat peluang transisi moderat (`32,7%`), sementara Indonesia (`0,0%`), India (`0,0%`), Brasil (`0,2%`), dan Vietnam (`0,6%`) masih didominasi peluang bertahan di Fase 0 pada horizon lima tahun.

---

## Struktur Repositori

```text
.
├── 01_Akuisisi_dan_Filter_Data.ipynb                        # Filter GMD.csv -> 20 negara (1950-2024)
├── 02_EDA_dan_Preprocessing.ipynb                           # Audit kelengkapan, EDA, imputasi aman & 18 fitur
├── 03_Pemodelan_dan_Hasil.ipynb                             # K-Means, ANN vs Pembanding, Permutation Importance & Proyeksi t+5
├── GMD_20negara_1950_2024.csv                               # Dataset terfilter 20 negara (1.500 x 162)
├── GMD_siap_pakai.csv                                       # Dataset siap pemodelan hasil rekayasa fitur (1.100 x 25)
├── Laporan_Akhir_Project_Kecerdasan_Artifisial_Kel 10.pdf   # Laporan Akhir (PDF)
├── Laporan_Akhir_Project_Kecerdasan_Artifisial.docx         # Laporan Akhir (Word)
├── PPT_Kelompok 10_Kecerdasan_Artifisial.pdf                # Slide Presentasi (PDF)
├── Laporan_Kemajuan_Project_Kecerdasan_Artifisial-.docx.pdf # Laporan Kemajuan (Tahap 2)
└── Proposal_Project_Akhir_KMeans_ANN.docx (1).pdf           # Proposal Project (Tahap 1)
```

---

## Sumber Dataset & Cara Menjalankan

- **Dataset Global Macro Database (`GMD.csv`):** Berkas mentah penuh (`57.392 × 162`, ~30 MB) tidak disertakan langsung di repositori ini dan dapat diunduh melalui [tautan Google Drive Dataset](https://drive.google.com/drive/folders/1FQNLmNKRxBykOQZvV8atjScJGn7N9-QF?usp=sharing).
- **Urutan Eksekusi Notebook:**
  1. *(Opsional jika ingin mengulang dari data mentah)* Letakkan `GMD.csv` di direktori yang sama, lalu jalankan `01_Akuisisi_dan_Filter_Data.ipynb` → menghasilkan `GMD_20negara_1950_2024.csv`.
  2. Jalankan `02_EDA_dan_Preprocessing.ipynb` → menghasilkan `GMD_siap_pakai.csv`.
  3. Jalankan `03_Pemodelan_dan_Hasil.ipynb` → menghasilkan seluruh evaluasi klaster, klasifikasi, visualisasi, dan proyeksi transisi 2025–2029.
- **Dependensi Python:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`.

---

## Referensi Utama

1. K. Müller, C. Xu, M. Lehbib, & Z. Chen (2025). *The Global Macro Database: A New International Macroeconomic Dataset*. NBER Working Paper No. 33714.
2. S. Basel, K. U. Gopakumar, & R. P. Rao (2022/2021). *Classification of countries based on development indices by using K-means and grey relational analysis*. GeoJournal, 87: 3915–3933.
3. E. Delahoz-Domínguez, A. Mendoza-Mendoza, & D. Visbal-Cadavid (2025). *Clustering of countries through UMAP and K-Means: A multidimensional analysis of development, governance, and logistics*. Logistics, 9(3): 108.
4. I. Gill & H. Kharas (2015). *The Middle-Income Trap Turns Ten*. World Bank Policy Research Working Paper No. 7403.
5. S. Gonzalez (2000). *Neural Networks for Macroeconomic Forecasting: A Complementary Approach to Linear Regression Models*. Department of Finance Canada Working Paper 2000-07.
6. Y. Liao (2017). *Machine learning in macro-economic series forecasting*. International Journal of Economics and Finance, 9(12): 71–83.
