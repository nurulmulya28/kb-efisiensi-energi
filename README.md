# Sistem Cerdas Klasifikasi Efisiensi Energi Rumah Tangga Menggunakan HistGradientBoosting dan Explainable Boosting Machine serta Certainty Factor

Mata kuliah Kecerdasan Buatan (EEA63032), Proyek Final (UAS).
Nama: Nurul Mulya Azahra | NIM: E1E125095

## 1. Masalah
Penghuni rumah tangga sulit menilai apakah penggunaan listriknya efisien atau boros, terutama pada pemakaian AC dan lampu. Sistem ini mengklasifikasikan efisiensi energi menjadi tiga kelas (Efisien, Sedang, Boros) dengan HistGradientBoosting dan Explainable Boosting Machine, lalu memberi rekomendasi tindakan melalui aturan IF–THEN dengan forward chaining dan certainty factor. Penggunanya adalah penghuni rumah tangga, dengan data suhu, kelembapan, luas bangunan, jumlah penghuni, status AC dan lampu, energi terbarukan, waktu, dan konsumsi energi. Data bersifat sintetis (1.000 baris), sehingga sistem ini adalah prototipe.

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
