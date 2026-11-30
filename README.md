# UTS Machine Learning: Klasifikasi Pendapatan Individu (Adult Census Income)
Anggota Kelompok:

*Rusdi Aditya (251552010022)*
*Zahran Hilal Ramadhan (251552010053)*
Sumber Dataset:

UCI Machine Learning Repository: Adult Dataset (32.537 baris bersih, 14 kolom)
Kaggle Mirror: Adult Census Income
Paper Rujukan Utama (Format IEEE):

[1] R. Kohavi, "Scaling Up the Accuracy of Naive-Bayes Classifiers: a Decision-Tree Hybrid," in Proceedings of the Second International Conference on Knowledge Discovery and Data Mining (KDD-96), Portland, OR, USA, 1996, pp. 202–207.

Tautan Paper: AAAI Digital Library
Ringkasan Metodologi Rujukan: Penelitian Kohavi (1996) memperkenalkan dataset sensus Adult untuk memprediksi apakah penghasilan tahunan seseorang melebihi $50.000 (>50K vs <=50K) menggunakan pendekatan supervised learning, khususnya membandingkan algoritma Decision Tree dan Naive Bayes. Pada notebook ini, eksperimen diadaptasi dengan pipeline prapemrosesan anti-kebocoran data (imputation, StandardScaler, OneHotEncoder), pembagian data terstratifikasi 80:20, penyetelan hyperparameter menggunakan 5-Fold Stratified Cross Validation, serta analisis signifikansi statistik dan keadilan model (fairness).
