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
* **UCI Machine Learning Repository:** *Adult Dataset* (`32.537` baris bersih, `14` fitur/kolom)
* **Kaggle Mirror:** *Adult Census Income*

### Paper Rujukan (Format IEEE)
> [1] R. Kohavi, "Scaling Up the Accuracy of Naive-Bayes Classifiers: a Decision-Tree Hybrid," in *Proceedings of the Second International Conference on Knowledge Discovery and Data Mining (KDD-96)*, Portland, OR, USA, 1996, pp. 202–207.

* **Tautan Paper:** AAAI Digital Library

---

## Ringkasan Metodologi

Penelitian rujukan Kohavi (1996) memperkenalkan dataset sensus **Adult** untuk tugas klasifikasi biner pendapatan (`>50K` vs `<=50K`), dengan fokus awal pada perbandingan **Decision Tree** dan **Naive Bayes**.

Dalam proyek ini, metodologi diadaptasi ke dalam alur eksperimen modern yang terukur:
1. **Pembersihan & Pembagian Data:** Pembagian data latih dan data uji secara terstratifikasi (*stratified split*) dengan rasio `80:20` untuk menjaga proporsi kelas target.
2. **Pipeline Prapemrosesan Anti-Kebocoran Data:** Seluruh transformasi diisolasi dalam *pipeline* yang di-*fit* hanya pada data latih, meliputi *imputation* nilai hilang, penskalaan fitur numerik (`StandardScaler`), dan pengkodean fitur kategorikal (`OneHotEncoder`).
3. **Eksperimen & Penyetelan Hyperparameter:** Evaluasi model menggunakan *5-Fold Stratified Cross Validation* (mencakup model *baseline* seperti `DummyClassifier` serta beberapa algoritma klasifikasi seperti `DecisionTreeClassifier`, `GaussianNB`, dan `KNeighborsClassifier`).
4. **Evaluasi Lanjutan:** Pengukuran metrik klasifikasi pada data uji, uji signifikansi statistik antarmodel, serta analisis keadilan prediksi (*fairness*) lintas kelompok demografis.

---
