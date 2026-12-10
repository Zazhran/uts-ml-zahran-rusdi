# Catatan Penggunaan Alat Bantu AI (AI-USAGE)

Dokumen ini mencatat penggunaan alat bantu AI/LLM selama pengerjaan tugas besar UTS Machine Learning (**Klasifikasi Pendapatan Individu — Adult Census Income**), sesuai ketentuan integritas akademik pada dokumen instruksi UTS (`P08-uts-tugas-besar.pdf`).

## Anggota Kelompok
| Nama | NIM |
| :--- | :--- |
| **Rusdi Aditya** | `251552010022` |
| **Zahran Hilal Ramadhan** | `251552010053` |

---

## Rincian Penggunaan Alat Bantu AI

| Alat Bantu AI | Bagian yang Dibantu | Yang Diperiksa & Diubah oleh Kelompok |
| :--- | :--- | :--- |
| **Gemini** | **Pemetaan instruksi & desain eksperimen:** Mengunggah dokumen instruksi UTS (`P08-uts-tugas-besar.pdf`) untuk memetakan sepuluh kebutuhan wajib (W1–W10), struktur repositori, serta alur protokol evaluasi bebas kebocoran data (*data leakage*). | Memastikan seluruh kebutuhan wajib (W1–W10) terpenuhi, menyesuaikan pilihan dataset (*Adult Census Income* — Jalur B) serta tiga keluarga model klasik (`DecisionTreeClassifier`, `GaussianNB`, `KNeighborsClassifier`) dan *baseline* (`DummyClassifier`) agar sesuai cakupan materi Pertemuan 2–7. |
| **Gemini** | **Pengembangan kode & *debugging*:** Penyusunan struktur kode pada notebook eksperimen (`notebooks/01_eda.ipynb`, `02_model.ipynb`, dan `03_analisis.ipynb`), meliputi `ColumnTransformer`, `Pipeline`, `GridSearchCV` dengan *5-Fold Stratified Cross Validation*, perhitungan *Bootstrap Confidence Interval 95%*, uji-t berpasangan, pengukuran *training/inference time*, serta audit keadilan (*fairness*) berdasarkan atribut `sex`. | Memastikan seluruh transformasi praproses (*imputation*, *scaling*, *one-hot encoding*) hanya di-*fit* pada data latih, mengunci indeks data uji pada `data/split_uji.csv`, menjalankan seluruh notebook melalui *Restart and Run All* tanpa *error*, dan memverifikasi bahwa seluruh angka metrik berasal dari *output* eksekusi nyata. |
| **Gemini** | **Struktur penulisan & *crosscheck* rujukan:** Perapian `README.md`, kerangka laporan PDF (8–12 halaman), format sitasi IEEE, serta pengecekan kesesuaian metodologi terhadap paper rujukan utama (*Ding et al., 2021/2022*) dan referensi pendukung (*Kohavi, 1996*). | Memeriksa ulang keakuratan klaim terhadap paper rujukan asli (membedakan model pada paper rujukan dengan model klasik yang dievaluasi pada UTS), menyinkronkan angka tabel di laporan dengan *output* notebook, serta menyunting ulang bagian analisis *error*, risiko, dan keterbatasan penelitian. |

---

## Pernyataan Integritas & Verifikasi
1. **Keaslian Angka Hasil:** Seluruh angka metrik (*F1-score*, *Confidence Interval 95%*, uji-t berpasangan, *training/inference time*, dan ketimpangan *Recall* per gender) dihasilkan langsung dari eksekusi nyata notebook di Google Colab/lingkungan Python lokal, bukan karangan alat bantu AI.
2. **Verifikasi Referensi:** Seluruh kutipan, tahun publikasi, dan angka acuan dari paper rujukan telah diperiksa kembali terhadap dokumen sumber aslinya.
3. **Pemahaman Kode:** Seluruh anggota kelompok telah mempelajari alur *pipeline*, *hyperparameter tuning*, dan skrip evaluasi yang digunakan serta siap menjelaskan implementasinya saat sesi presentasi dan tanya jawab.