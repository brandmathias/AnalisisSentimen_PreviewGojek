# 🤖 NLP Sentiment Classification — Gojek App Reviews
Klasifikasi sentimen review aplikasi **Gojek** menjadi tiga kelas:

- 😊 Positive  
- 😐 Neutral  
- 😠 Negative  

Proyek ini merupakan tugas akhir mata kuliah:

**Topik Khusus Teknik Informatika — Semester 6**  
Program Studi **Teknik Informatika — Universitas Sam Ratulangi**

---

## 🎯 Tujuan Proyek

- 🔎 Melakukan analisis sentimen terhadap review aplikasi Gojek
- 🧹 Menerapkan tahapan preprocessing teks pada Bahasa Indonesia
- 🧠 Membangun model machine learning berbasis NLP
- 📊 Mengevaluasi akurasi model menggunakan metrik klasifikasi
- 🎓 Mengimplementasikan konsep text classification pada studi kasus nyata

Spesifikasi tugas mengacu pada dokumen proyek mata kuliah fileciteturn4file0.

---

## 🗂️ Dataset

📦 Sumber dataset: **Kaggle — Gojek App Reviews (Bahasa Indonesia)**  
Berisi review pengguna aplikasi Gojek dengan berbagai label sentimen.

Tahapan yang dilakukan meliputi:

- Exploratory Data Analysis (EDA)
- Data cleaning & preprocessing
- Transformasi teks menjadi fitur
- Pemodelan & evaluasi kinerja model

---

## 🧹 Tahapan Preprocessing

- 🧾 Case folding
- ✂️ Cleansing (remove URL, emoji, symbols)
- 🧩 Tokenization
- 🗑️ Stopword removal
- 🔁 Normalisasi kata tidak baku
- 🎯 Label encoding
- 🔡 Text vectorization (TF‑IDF)

---

## 🧠 Pemodelan & Pelatihan

Pembagian dataset:

- 70% — Training data  
- 30% — Testing data  

Jika diperlukan validasi internal:

- 80% — Train split
- 20% — Validation split

Algoritma yang digunakan (berdasarkan eksperimen notebook):

- 📌 Logistic Regression
- 📌 Naive Bayes
- 📌 Support Vector Machine (SVM)

---

## 📊 Evaluasi Model

Metrik evaluasi yang disajikan:

- 📈 Confusion Matrix
- ✔️ Accuracy
- 🎯 Precision
- 🔁 Recall
- 📊 Performa per kelas sentimen

Model juga diuji menggunakan **5 input komentar buatan sendiri** sesuai ketentuan tugas.

---

## 🚀 Cara Menjalankan Project

1️⃣ Buka file notebook:

```
3042F_Kelompok_10_Project_NLP.ipynb
```

2️⃣ Jalankan di:

- Google Colab (direkomendasikan)
- Jupyter Notebook

3️⃣ Pastikan dependency berikut tersedia:

- 🐍 Python
- 🧠 scikit‑learn
- 📚 pandas
- 🔡 nltk
- 📊 matplotlib / seaborn

4️⃣ Jalankan sel secara berurutan mulai dari preprocessing → training → evaluasi.

---

## 📂 Struktur Proyek (Ringkas)

```text
/NLP-Gojek-Sentiment-Classification
 ├── data/               # dataset & hasil preprocessing
 ├── models/             # output model (jika disimpan)
 ├── notebook/
 │   └── 3042F_Kelompok_10_Project_NLP.ipynb
 ├── docs/               # laporan & hasil analisis
 └── README.md
```

> Struktur dapat disesuaikan dengan repository final di GitHub.

---

## 👥 Anggota Kelompok

- BRANDO M. ZUSRIADI  
- SAVIO H. PALENDENG  
- VINCENT J. DAREDA  

Program Studi  
**Teknik Informatika — Universitas Sam Ratulangi**

---

## 📌 Status Proyek

🟢 Academic Project — Completed  
🏫 Domain: Natural Language Processing / Text Classification

---

## 📜 Catatan Lisensi

Repository ini dibuat untuk keperluan akademik & pembelajaran.  
Penggunaan ulang diperbolehkan dengan mencantumkan atribusi.

