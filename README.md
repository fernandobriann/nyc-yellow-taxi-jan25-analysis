# NYC Yellow Taxi Trip Analysis – January 2025

## Repository Outline

description.md - Dokumentasi lengkap project

P0M1_fernando_brian.ipynb - Python notebook berisi proses data loading, cleaning, eksplorasi, visualisasi, dan analisis statistik

P0M1_fernando_brian_dataset.csv - Dataset hasil sampling yang digunakan untuk analisis

https://public.tableau.com/app/profile/fernando.brian/viz/Milestone_1_Fernando_Brian/DataVisualization - Dokumentasi dashboard Tableau

## Problem Background

Transportasi taxi merupakan salah satu moda transportasi utama di kota besar seperti New York. Dengan volume perjalanan yang mencapai jutaan transaksi setiap bulan, analisis terhadap pola perjalanan dan tarif menjadi penting untuk memahami perilaku mobilitas masyarakat serta pola transaksi pembayaran.

Project ini bertujuan untuk menganalisis perbedaan rata-rata tarif perjalanan antara hari kerja (weekday) dan akhir pekan (weekend), serta mengidentifikasi pola distribusi tarif dan metode pembayaran berdasarkan data NYC Yellow Taxi Januari 2025.

Analisis ini dilakukan menggunakan pendekatan statistik deskriptif, visualisasi data, serta uji statistik inferensial untuk memastikan apakah perbedaan yang ditemukan signifikan secara statistik.

---

## Project Output

Output dari project ini meliputi:

- Python Notebook berisi:
  - Data loading dan data cleaning
  - Exploratory Data Analysis (EDA)
  - 4 visualisasi utama
  - Statistik deskriptif
  - Uji Independent T-Test
  - Insight dan kesimpulan

- Dashboard interaktif menggunakan Tableau Public yang menampilkan:
  - Tren jumlah perjalanan harian
  - Distribusi total tarif
  - Distribusi metode pembayaran
  - Perbandingan rata-rata tarif weekday vs weekend

---

## Data

Sumber data:
NYC Taxi & Limousine Commission (TLC)  
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Dataset yang digunakan:
`yellow_tripdata_2025-01.parquet`

Dataset asli memiliki lebih dari 3 juta baris data. Untuk efisiensi komputasi dan pengelolaan repository, dilakukan random sampling sekitar ±200.000 baris.

Setelah proses data cleaning, dataset final yang dianalisis berjumlah sekitar 162.000+ baris dengan 23 kolom utama, termasuk:

- tpep_pickup_datetime
- tpep_dropoff_datetime
- trip_distance
- payment_type
- total_amount
- dll.

Karakteristik data:

- Distribusi total_amount bersifat right-skewed
- Terdapat outlier pada nilai tarif tinggi
- Tidak semua kolom digunakan dalam analisis

---

## Method

Metode yang digunakan dalam project ini meliputi:

1. Data Cleaning
   - Konversi tipe data datetime
   - Pembuatan fitur tambahan (day_name, is_weekend, trip_duration)
   - Filtering nilai tidak wajar

2. Exploratory Data Analysis (EDA)
   - Visualisasi tren jumlah perjalanan per hari
   - Distribusi total fare amount
   - Distribusi metode pembayaran
   - Perbandingan rata-rata tarif weekday vs weekend

3. Statistik Deskriptif
   - Mean
   - Median
   - Standard deviation
   - Quartile analysis
   - Identifikasi outlier

4. Statistik Inferensial
   - Independent Two-Sample T-Test
   - Hipotesis:
     - H0: Tidak terdapat perbedaan rata-rata total_amount antara weekday dan weekend
     - H1: Terdapat perbedaan rata-rata total_amount antara weekday dan weekend
   - Alpha = 0.05

Hasil uji menunjukkan bahwa terdapat perbedaan yang signifikan secara statistik antara weekday dan weekend, meskipun selisih rata-rata relatif kecil secara praktis.

---

## Stacks

Tools & Technologies:

- Python
- Pandas
- Matplotlib
- SciPy
- Jupyter Notebook
- Tableau Public

---

## Reference

Dataset:
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Data Dictionary:
[NYC Yellow Taxi Trip Records Data Dictionary (March 2025)](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf)

Dashboard Tableau:
https://public.tableau.com/app/profile/fernando.brian/viz/Milestone_1_Fernando_Brian/DataVisualization

---

**Referensi tambahan:**

- [Basic Writing and Syntax on Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Contoh readme](https://github.com/fahmimnalfrzki/Swift-XRT-Automation)
- [Another example](https://github.com/sanggusti/final_bangkit) (**Must read**)
- [Additional reference](https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/)
