# Klasifikasi dan Peringatan Kekeringan Meteorologis Sulawesi Tenggara (HTH)

Sistem klasifikasi tingkat kekeringan meteorologis berbasis **Hari Tanpa Hujan (HTH)** dan prakiraan **H+1 sampai H+7** untuk wilayah Sulawesi Tenggara dengan menggabungkan **LightGBM**, **Naive Bayes**, dan **Forward Chaining Certainty Factor (FC-CF)**.

## Ringkasan Proyek
Kekeringan meteorologis yang ditandai deret hari dengan curah hujan `< 1 mm` (HTH) berdampak pada pertanian dan ketersediaan air. Proyek ini menyatukan pendekatan *machine learning* dan sistem pakar berbasis aturan transparan (`R1–R9`) untuk:
- Mengklasifikasikan kondisi HTH ke dalam 7 kelas (`Tidak Kering` s.d. `Ekstrem`) dan 4 tingkat peringatan indikatif (`Aman`, `Waspada`, `Siaga`, `Awas`).
- Memberikan prakiraan `H+1` hingga `H+7` dan membandingkannya dengan *baseline* persistensi.
- Menyediakan status kesepakatan antar-metode agar hasil yang tidak sepakat dapat ditandai untuk diverifikasi.

## Data & Fitur
- **Periode & Jumlah Data:** 1.325 hari data meteorologi harian Sulawesi Tenggara (16 Januari 2023 – 1 September 2026).
- **Pembagian Kronologis:** 716 hari data latih dan 609 hari data uji (dilengkapi validasi silang deret waktu 5 lipatan pada data latih).
- **Fitur:** Variabel cuaca harian serta akumulasi curah hujan dan jumlah hari hujan pada jendela `7, 14, 30, 60, dan 90` hari (tanpa menyertakan kolom target/turunan HTH untuk mencegah kebocoran data).

## Ringkasan Hasil (Data Uji 609 Hari)
- **Akurasi Klasifikasi:** LightGBM (`86,54%`), Naive Bayes (`77,01%`), FC-CF (`78,7%`), dan Hybrid (`85,88%`).
- **Status Kesepakatan Hybrid:** Mencapai akurasi `92,91%` saat ketiga metode sepakat penuh, dan menandai kasus yang memerlukan verifikasi ketika terjadi perbedaan.
- **Prakiraan H+1 s.d. H+7:** Mengungguli *baseline* persistensi di seluruh horizon (`71,71%` pada `H+1` hingga `42,36%` pada `H+7`), serta lebih tepat dibaca sebagai kecenderungan statistik.

## Cara Menjalankan
1. *Clone* repository ini atau buka *notebook* di **Google Colab**.
2. Pasang pustaka yang dibutuhkan (sesuaikan dengan skrip/kebutuhan di repository, misalnya `numpy`, `pandas`, `scikit-learn`, `lightgbm`, dan `gradio`).
3. Jalankan *notebook* / skrip pelatihan dan evaluasi, atau buka antarmuka **Gradio** untuk memeriksa klasifikasi per tanggal serta prakiraan 7 hari.

## Keterbatasan, Etika & Disclaimer
- **Bukan Peringatan Resmi:** Sistem ini merupakan alat bantu pemantauan berbasis data historis dan **bukan pengganti peringatan resmi BMKG**.
- **Privasi & Transparansi:** Menggunakan data meteorologi tanpa data pribadi; aturan `FC-CF` dapat ditelusuri dan hasil yang tidak sepakat diarahkan untuk verifikasi manusia.
- **Keterbatasan Data:** Cakupan data masih terbatas pada satu wilayah dengan variasi antar-lipatan pada validasi silang serta jumlah kasus yang sangat sedikit pada kelas ekstrem di data uji.
