# Dokumentasi Dataset Praktikum Pertemuan 12

Dokumen ini menjelaskan dua berkas dataset Titanic yang digunakan dalam praktikum sesuai **Bagian 2.2 Modul Praktikum Data Mining (UNP 2026)**.

## 1. Sumber Dataset yang Digunakan

| File / Sumber | Lokasi | Dimensi | Format Nilai Hilang | Keterangan Label & Atribut | Digunakan Pada |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `titanic.csv` | Diunduh langsung dari [repositori seaborn-data](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv) | 891 baris × 15 kolom | `NaN` / kosong | `survived` bertipe integer (`0` = tidak selamat, `1` = selamat); `pclass` bertipe integer (`1`, `2`, `3`) | Notebook Python (`01_praktikum_python.ipynb` & `02_tugas_praktikum.ipynb`) |
| `titanic_weka.csv` | Berkas asli di root proyek (`../titanic_weka.csv`) | 891 baris × 8 kolom terpilih | Tanda tanya (`?`) | `survived` bernilai `ya` / `tidak`; `pclass` bernilai `kelas1` / `kelas2` / `kelas3` | Weka Explorer & RapidMiner (Altair AI Studio), serta verifikasi di Tugas 2 |

## 2. Rincian 8 Atribut Terpilih pada Pemodelan Utama

| Atribut | Tipe Konseptual | Keterangan |
| :--- | :--- | :--- |
| `pclass` | Kategorikal | Kelas tiket penumpang (`1`, `2`, `3` atau `kelas1`, `kelas2`, `kelas3`) |
| `sex` | Kategorikal | Jenis kelamin (`male`, `female`) |
| `age` | Numerik | Usia penumpang; terdapat **177 nilai hilang** (~19,87%) |
| `sibsp` | Numerik | Jumlah saudara kandung / pasangan yang ikut berlayar |
| `parch` | Numerik | Jumlah orang tua / anak yang ikut berlayar |
| `fare` | Numerik | Harga tiket penumpang |
| `embarked` | Kategorikal | Pelabuhan keberangkatan (`C` = Cherbourg, `Q` = Queenstown, `S` = Southampton); terdapat **2 nilai hilang** |
| `survived` | Target (Label) | Status keselamatan: `0` / `tidak` (549 orang; 61,62%) dan `1` / `ya` (342 orang; 38,38%) |

## 3. Catatan Penting

1. **Mengapa tidak dibuat salinan lokal `titanic.csv` di folder `data/` atau versi dataset alternatif?**
   - Sesuai instruksi modul Bagian 2.2 dan Bagian 4.1, notebook Python mengunduh dataset resmi langsung melalui URL GitHub `seaborn-data` agar eksperimen bersifat konsisten dan terstandardisasi bagi seluruh mahasiswa.
   - Berkas `../titanic_weka.csv` merupakan berkas resmi pendamping modul yang telah diformat khusus agar Weka Explorer dan RapidMiner langsung mengenali tanda `?` sebagai *missing value* serta `pclass` dan `survived` sebagai atribut nominal/binominal. Berkas tersebut tidak diubah ataupun digandakan agar integritas sumber tetap terjaga.
