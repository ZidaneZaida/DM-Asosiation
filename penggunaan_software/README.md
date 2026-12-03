# Praktikum Pertemuan 12 Data Mining — Penggunaan Perangkat Lunak Data Mining

Repositori proyek ini berisi implementasi lengkap praktikum dan tugas pertemuan ke-12 mata kuliah **Data Mining** berdasarkan dokumen [`Modul_Praktikum_Data_Mining_Pertemuan12_Perangkat_Lunak_Data_Mining.md`](Modul_Praktikum_Data_Mining_Pertemuan12_Perangkat_Lunak_Data_Mining.md).

## Struktur Folder Proyek

```text
penggunaan_software/
├── Modul_Praktikum_Data_Mining_Pertemuan12_Perangkat_Lunak_Data_Mining.md  # Modul instruksi utama
├── titanic_weka.csv                        # Dataset resmi untuk Weka & RapidMiner (891 × 8)
├── requirements.txt                        # Daftar pustaka Python yang diperlukan
├── README.md                               # Dokumentasi proyek ini
├── data/
│   └── README.md                           # Dokumentasi sumber & struktur dataset Titanic
├── notebooks/
│   ├── 01_praktikum_python.ipynb           # Praktikum Bagian A modul (Subbab 4.1–4.7)
│   └── 02_tugas_praktikum.ipynb            # Pengerjaan & dokumentasi Tugas 1–5 (Bagian 7)
├── models/
│   └── model_titanic_dt.joblib             # Pipeline Decision Tree terlatih hasil Subbab 4.6
└── laporan/
    ├── Laporan_Praktikum_Pertemuan12_Data_Mining.docx # Laporan siap edit & ekspor PDF (ter-audit gaya penulisan)
    ├── kerangka_laporan_praktikum.md                  # Sumber teks laporan format Markdown
    └── assets/                                      # Grafik output Python & slot screenshot Weka/RapidMiner
        └── README.md
```

## Persiapan Lingkungan Python

Pastikan menggunakan **Python 3.10+** (diuji pada Python 3.13.18, `scikit-learn 1.9.1`, `pandas 3.1.1`).

```bash
# Menggunakan conda environment yang sudah tersedia
conda activate data-mining

# Atau instalasi manual via pip
pip install -r requirements.txt
```

## Cara Menjalankan Notebook

1. Buka Jupyter Notebook / JupyterLab atau VS Code pada root folder proyek:
   ```bash
   jupyter notebook
   ```
2. Jalankan secara berurutan:
   - `notebooks/01_praktikum_python.ipynb` — membangun pipeline preprocessing, membandingkan Decision Tree, Naive Bayes, dan k-NN dengan 10-fold Stratified CV, menyimpan model ke `models/model_titanic_dt.joblib`, dan mendemonstrasikan *data leakage* dengan kolom `alive`.
   - `notebooks/02_tugas_praktikum.ipynb` — mengerjakan Tugas 1 (tuning Decision Tree), Tugas 2 (panduan & template pencatatan Weka + perbandingan 891 data), Tugas 3 (dokumentasi RapidMiner), Tugas 4 (audit 15 kolom *data leakage* vs redundansi), dan Tugas 5 (kerangka pemilihan tools & template PjBL).
3. Atau eksekusi non-interaktif melalui terminal:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace notebooks/01_praktikum_python.ipynb
   jupyter nbconvert --to notebook --execute --inplace notebooks/02_tugas_praktikum.ipynb
   ```

## Bagian Manual yang Perlu Dilengkapi Mahasiswa

Eksperimen pada **Weka Explorer** dan **RapidMiner (Altair AI Studio)** membutuhkan interaksi GUI secara langsung pada komputer Anda menggunakan berkas `titanic_weka.csv`:
- Lakukan eksperimen **Weka** (`J48`, `NaiveBayes`, `IBk` di dalam `FilteredClassifier` + `ReplaceMissingValues`, 10-fold CV), catat angka aktualnya ke `notebooks/02_tugas_praktikum.ipynb` (Tugas 2) dan `laporan/kerangka_laporan_praktikum.md`.
- Lakukan eksperimen **RapidMiner** (`Read CSV` → `Cross Validation` 10-fold dengan `Replace Missing Values` + `Decision Tree`), simpan berkas proses `.rmp`, dan simpan tangkapan layar ke `laporan/assets/`.
- Lengkapi identitas pada halaman Cover serta detail proyek kelompok (Tugas 5) di `laporan/kerangka_laporan_praktikum.md` sebelum mengekspor ke PDF (`NIM_Nama_PraktikumToolsDM.pdf`).
