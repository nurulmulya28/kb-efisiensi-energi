# Klasifikasi Efisiensi Energi Rumah Tangga (UAS Kecerdasan Buatan)

Mata kuliah Kecerdasan Buatan (EEA63032), Proyek Final (UAS).
Nama: [ISI NAMA] | NIM: [ISI NIM]

## 1. Masalah
[ISI: masalah pemborosan listrik rumah tangga di Kendari / Sulawesi Tenggara, siapa penggunanya, data apa yang dibutuhkan. 3 sampai 5 kalimat.]

## 2. Sistem
Sistem terdiri dari lima komponen:

| No | Komponen | Isi | Lokasi |
|----|----------|-----|--------|
| 1 | Analisis masalah | [ISI] | README bagian 1 dan paper |
| 2 | Model machine learning | HistGradientBoosting dan Explainable Boosting Machine, dibandingkan | `notebooks/`, `src/` |
| 3 | Komponen AI klasik | Aturan IF-THEN (minimal 8), forward chaining, certainty factor | `src/` |
| 4 | Etika dan keberlanjutan | Bias, privasi, risiko salah prediksi, mitigasi, SDGs | `docs/` dan paper |
| 5 | Aplikasi sederhana | [Streamlit / Gradio], tautan: [ISI SETELAH DEPLOY] | `app/` |

[ISI: diagram arsitektur singkat atau tautan ke gambar]

## 3. Data
- Berkas: `data/DATASET_Efisiensi_Energi_Rumah_Tangga.xlsx` (1.000 baris).
- Sumber dan lisensi: lihat `data/README.md`.
- Label efisiensi (Efisien, Sedang, Boros) dibuat dari tersil `EnergyConsumption`. Kolom itu tidak dipakai sebagai fitur.

## 4. Cara menjalankan
```bash
pip install -r requirements.txt
# jalankan notebook di notebooks/
# jalankan aplikasi (setelah dibuat):
# streamlit run app/app.py
```

## 5. Hasil utama
[ISI SETELAH EKSPERIMEN: tabel akurasi, presisi, recall, F1, dan hasil validasi silang kedua model.]

## 6. Keterbatasan
- Data sintetis dan bukan dari Sulawesi Tenggara; dipakai sebagai prototipe.
- 3,9% nilai `RenewableEnergy` diisi median.
- [ISI keterbatasan lain yang Anda temukan]

## 7. Pernyataan penggunaan AI
Lihat `docs/PERNYATAAN_PENGGUNAAN_AI.md`.
