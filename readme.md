# Analisis Prediksi Penyakit Jantung (Heart Disease Prediction)

> **Ujian Akhir Semester (UAS) - Kecerdasan Buatan**
>
> Project ini bertujuan untuk memprediksi risiko penyakit jantung menggunakan algoritma Machine Learning: **Decision Tree**.

---

## 👨‍💻 Identitas Mahasiswa
| Atribut | Detail |
| :--- | :--- |
| **Nama** | **Muhamad Ario Isnandar** |
| **NIM** | **231011401602** |
| **Kelas** | **05TPLE013** |
| **Semester** | **5** |
| **Program Studi** | **Teknik Informatika** |

---

## 📄 Deskripsi Project
Penyakit jantung adalah salah satu penyebab kematian utama di dunia. Diagnosis dini sangat penting untuk pencegahan. Project ini memanfaatkan dataset klinis untuk membangun model klasifikasi yang dapat memprediksi apakah pasien berisiko terkena penyakit jantung (*Presence*) atau sehat (*Absence*).

**Metode yang digunakan:**
* **Algoritma:** Decision Tree Classifier (Scikit-Learn).
* **Preprocessing:** Label Encoding & Data Splitting (80:20).
* **Evaluasi:** Confusion Matrix, Accuracy, Precision, Recall.

---

## 📊 Hasil Analisis (Key Findings)
Berdasarkan eksperimen yang dilakukan, berikut adalah ringkasan performa model:

* **Akurasi Model:** `77.05%`
* **Parameter Terbaik:** `max_depth=3`, `criterion='gini'`
* **Faktor Risiko Utama (Root Node):**
    * **Chest Pain Type (Tipe Nyeri Dada):** Menjadi indikator paling dominan dalam memisahkan pasien sakit dan sehat.
    * **ST Depression & Thallium Test:** Menjadi indikator pendukung di level percabangan berikutnya.

---

## 🛠️ Tech Stack
Project ini dibangun menggunakan teknologi dan library berikut:
* ![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
* ![Pandas](https://img.shields.io/badge/Library-Pandas-150458)
* ![NumPy](https://img.shields.io/badge/Library-NumPy-013243)
* ![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-F7931E)
* ![Matplotlib](https://img.shields.io/badge/Viz-Matplotlib-11557c)
