# Sistem Penilaian Tingkat Kerawanan Malnutrisi & Prioritas Intervensi Gizi Berbasis Logika Fuzzy

## Masalah yang diselesaikan
Penentuan tingkat urgensi atau prioritas intervensi program gizi anak balita di suatu wilayah sering kali memiliki ambang batas indikator yang bersifat kabur (*fuzzy*) dan saling tumpang tindih antara satu kategori dengan kategori lainnya. Jika menggunakan batas tegas (*crisp*), wilayah dengan angka prevalensi yang berada di perbatasan kategori (misalnya stunting 29,9% vs 30,1%) akan mendapat perlakuan kebijakan yang sangat berbeda. Aplikasi ini menyelesaikan masalah tersebut dengan mengombinasikan tiga indikator utama malnutrisi anak balita (**Stunting**, **Wasting**, dan **Underweight**) menggunakan metode **Logika Fuzzy Mamdani** untuk menghasilkan skor prioritas intervensi gizi yang terukur dan kontinu (skala 0–100).

## Dataset
- **Nama File:** `country-wise-average.csv` (UNICEF / WHO / World Bank Joint Child Malnutrition Estimates)
- **Sumber:** https://www.kaggle.com/code/tanyajain3108/how-can-we-prevent-malnutrition-in-children/notebook (Dataset Input: *Malnutrition Across the Globe*)
- **Lisensi:** Apache License 2.0 (Sumber Notebook Kaggle) / CC0 Public Domain (Dataset Dasar)
- **Jumlah Data:** 152 baris (negara) dan 8 kolom fitur (150 baris data valid setelah tahap *preprocessing* penghapusan 2 baris *missing values* pada fitur target)
- **Fitur yang Digunakan:** `Country` (identitas sampel uji), `Stunting` (%), `Wasting` (%), dan `Underweight` (%)

## Metode
Sistem dirancang menggunakan metode **Logika Fuzzy Mamdani** dengan pustaka `scikit-fuzzy` dan antarmuka web interaktif **Streamlit**:
1. **Fuzzifikasi (3 Variabel Input & 1 Variabel Output):**
   - `Stunting` (0–60%): *Rendah* `trapmf([0, 0, 10, 20])`, *Sedang* `trimf([15, 25, 35])`, *Tinggi* `trapmf([30, 40, 60, 60])`
   - `Wasting` (0–25%): *Rendah* `trapmf([0, 0, 3, 6])`, *Sedang* `trimf([4, 8, 12])`, *Tinggi* `trapmf([10, 15, 25, 25])`
   - `Underweight` (0–50%): *Rendah* `trapmf([0, 0, 5, 10])`, *Sedang* `trimf([8, 15, 22])`, *Tinggi* `trapmf([18, 25, 50, 50])`
   - `Prioritas Intervensi` (0–100): *Rendah* `trapmf([0, 0, 20, 40])`, *Sedang* `trimf([30, 50, 70])`, *Tinggi* `trapmf([60, 80, 100, 100])`
2. **Basis Pengetahuan (Inferensi):** Menggunakan **27 aturan `IF-THEN`** lengkap ($3 \times 3 \times 3$) dengan operator `AND` berdasarkan akumulasi tingkat keparahan ketiga indikator gizi.
3. **Defuzzifikasi:** Menggunakan metode **Centroid** (*Center of Gravity*) untuk mengubah himpunan fuzzy output menjadi nilai tegas (*crisp*) pada rentang 0–100.

## Hasil & evaluasi
Pengujian verifikasi sistem dilakukan menggunakan 8 sampel negara dari dataset untuk mewakili spektrum kondisi gizi rendah, sedang, hingga tinggi:

| No | Negara (Kasus Uji) | Stunting (%) | Wasting (%) | Underweight (%) | Skor Fuzzy | Kategori Keputusan Sistem |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | JAPAN | 7.10 | 2.30 | 3.40 | 15.56 | Prioritas Rendah (Aman) |
| 2 | ARGENTINA | 10.03 | 2.15 | 2.60 | 15.56 | Prioritas Rendah (Aman) |
| 3 | BRAZIL | 13.13 | 2.30 | 3.93 | 17.51 | Prioritas Rendah (Aman) |
| 4 | ALBANIA | 24.16 | 7.76 | 7.70 | 50.00 | Prioritas Sedang (Waspada) |
| 5 | MALI | 34.41 | 13.24 | 26.67 | 82.12 | Prioritas Tinggi (Darurat Gizi) |
| 6 | INDONESIA | 38.36 | 11.38 | 24.36 | 82.58 | Prioritas Tinggi (Darurat Gizi) |
| 7 | AFGHANISTAN | 47.78 | 10.35 | 30.38 | 82.22 | Prioritas Tinggi (Darurat Gizi) |
| 8 | INDIA | 49.06 | 18.77 | 42.98 | 84.44 | Prioritas Tinggi (Darurat Gizi) |

**Analisis Verifikasi:** Sistem terbukti konsisten memetakan negara dengan prevalensi rendah (Japan, Argentina, Brazil) ke skor aman (< 20), kondisi transisi (Albania) tepat ke titik tengah waspada (50.00), serta negara dengan beban malnutrisi tinggi (Mali, Indonesia, Afghanistan, India) ke status darurat intervensi gizi (> 82).

## Cara menjalankan
1. Pastikan Python 3 beserta seluruh dependensi terpasang di lingkungan kerja:
   ```bash
   pip install -r requirements.txt
