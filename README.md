# UTS Machine Learning: Klasifikasi Pendapatan Individu (Adult Census Income)

Repositori ini berisi implementasi eksperimen *supervised learning* untuk memprediksi apakah pendapatan tahunan individu melebihi `$50.000` (`>50K` vs `<=50K`) berdasarkan data sensus **Adult**. Eksperimen dirancang dengan alur *preprocessing* bebas kebocoran data (*data leakage*), validasi silang berstratifikasi, perbandingan beberapa algoritma klasifikasi, serta evaluasi signifikansi statistik dan keadilan model (*fairness*).

---

## Anggota Kelompok

| Nama | NIM | Peran / Kontribusi |
| :--- | :--- | :--- |
| **Rusdi Aditya** | `251552010022` | Anggota Kelompok & Pengembangan Eksperimen ML |
| **Zahran Hilal Ramadhan** | `251552010053` | Anggota Kelompok & Pengembangan Eksperimen ML |

---

## Sumber Dataset & Referensi Utama

### Dataset
- **UCI Machine Learning Repository:** *Adult Dataset* (`32.537` baris bersih, `13` fitur prediktor dan `1` target biner `income`)
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0)

### Paper Rujukan Utama (< 5 Tahun, Format IEEE)
> [1] F. Ding, M. Hardt, J. Miller, and L. Schmidt, "Retiring Adult: New Datasets for Fair Machine Learning," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 34, pp. 6478–6490, 2021 (arXiv:2108.04884v3, Jan. 2022).

### Referensi Pendukung
> [2] R. Kohavi, "Scaling Up the Accuracy of Naive-Bayes Classifiers: a Decision-Tree Hybrid," in *Proceedings of the Second International Conference on Knowledge Discovery and Data Mining (KDD-96)*, Portland, OR, USA, 1996, pp. 202–207.

---

## Ringkasan Metodologi & Replikasi

Penelitian rujukan Ding et al. (2022) mengkaji ulang dataset sensus **UCI Adult** untuk klasifikasi pendapatan biner (`>50K` vs `<=50K`), dengan melakukan pembuangan atribut bobot survei (`fnlwgt`), prapemrosesan standar (*one-hot encoding* dan *standardization*), pemodelan berbasis pohon keputusan, serta audit kesenjangan keadilan (*fairness*) berdasarkan atribut sensitif jenis kelamin (`sex`).

Dalam proyek ini, metodologi tersebut direplikasi dan diperluas ke dalam alur eksperimen modern tanpa kebocoran data:
1. **Pembersihan & Penguncian Data Uji:** Penghapusan duplikat serta kolom `fnlwgt`, diikuti pembagian data latih dan data uji secara terstratifikasi (*stratified split*) rasio `80:20` (`26.029` latih : `6.508` uji) yang dikunci pada `data/split_uji.csv`.
2. **Pipeline Prapemrosesan Anti-Kebocoran Data:** Seluruh transformasi diisolasi dalam `ColumnTransformer` dan `Pipeline` yang di-*fit* hanya pada data latih, meliputi *imputation* (*median*/*modus*), penskalaan fitur numerik (`StandardScaler`), dan pengkodean fitur kategorikal (`OneHotEncoder`).
3. **Eksperimen & Penyetelan Hyperparameter:** Evaluasi model menggunakan *5-Fold Stratified Cross Validation* (`GridSearchCV`) yang membandingkan model *baseline* `DummyClassifier` dengan tiga keluarga model klasik: `DecisionTreeClassifier`, `GaussianNB`, dan `KNeighborsClassifier`.
4. **Evaluasi Lanjutan & Audit Keadilan:** Pengukuran *F1-score*, *95% Bootstrap Confidence Interval*, uji-t berpasangan antarmodel teratas, serta audit keadilan lintas kelompok gender (`sex`) untuk memverifikasi temuan ketimpangan *Recall* pada paper Ding et al. (2022).
---
