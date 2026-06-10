# Analisis Sentimen Mobile Legends dengan SVD, DNN, dan SVM

Project ini berisi eksperimen analisis sentimen ulasan Mobile Legends dari Google Play Store. Alur utama berada di notebook `mlbb_svd_dnn_sentiment.ipynb`, mulai dari pengambilan data, preprocessing teks, ekstraksi fitur TF-IDF, reduksi dimensi dengan Truncated SVD, hingga pelatihan dan evaluasi model DNN serta SVM binary.

## Isi Project

- `mlbb_svd_dnn_sentiment.ipynb` - notebook eksperimen utama.
- `dataset_ulasan_mobile_legends_22mei2026_9juni2026.csv` / `.xlsx` - dataset ulasan awal.
- `dataset_ulasan_mobile_legends_preprocessed.csv` - dataset setelah preprocessing.
- `dataset_ulasan_mobile_legends_binary.csv` - dataset untuk klasifikasi binary.
- `hasil_evaluasi_dnn_svd.csv` - metrik evaluasi DNN + SVD.
- `hasil_evaluasi_svd_svm_binary.csv` - metrik evaluasi SVM binary + SVD.
- `ringkasan_eksperimen_svd_svm_binary.csv` - ringkasan konfigurasi dan hasil SVM binary.
- `hasil_prediksi_svd_svm_binary.csv` dan `kesalahan_klasifikasi_dnn_svd.csv` - hasil prediksi dan analisis kesalahan.
- `*.pkl` dan `*.keras` - artefak model, vectorizer, label encoder, dan SVD.

## Ringkasan Hasil

### SVD + SVM Binary

- Jumlah data: 30.737
- Data latih: 24.589
- Data uji: 6.148
- Fitur TF-IDF: 10.000
- Komponen SVD: 700
- Explained variance SVD: 0,5221
- Akurasi: 0,8393
- F1-score weighted: 0,8399

### DNN + SVD Multiclass

Hasil pada `hasil_evaluasi_dnn_svd.csv` menunjukkan performa rendah untuk klasifikasi tiga kelas:

- Akurasi: 0,0956
- F1-score weighted: 0,1004
- Recall kelas netral tinggi, tetapi precision sangat rendah.

Ini mengindikasikan model DNN cenderung bias ke kelas tertentu dan perlu ditinjau kembali, misalnya dari proses encoding label, distribusi kelas, loss function, class weight, atau mapping output prediksi.

## Instalasi

```bash
pip install -r requirements.txt
```

## Catatan Upload ke GitHub

File model dan artefak binary disiapkan untuk Git LFS melalui `.gitattributes`. Pastikan Git LFS aktif sebelum commit/push:

```bash
git lfs install
```

Dataset berisi `review_id` dan `user_name` dari ulasan publik. Jika repository akan dibuat publik, pertimbangkan untuk menghapus atau menganonimkan kolom tersebut.
