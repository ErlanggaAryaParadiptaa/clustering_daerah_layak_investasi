# Clustetring Daerah Layak Investasi

Tujuan : Proyek ini bertujuan untuk mengelompokkan (clustering) provinsi-provinsi di Indonesia berdasarkan indikator ekonomi makro dan ketenagakerjaan guna mengidentifikasi karakteristik wilayah yang lebih layak untuk investasi.

## Objective

- Mengelompokkan provinsi di Indonesia berdasarkan performa ekonomi dan ketenagakerjaan
- Mengidentifikasi pola dan karakteristik provinsi yang berpotensi tinggi untuk investasi
- Menerapkan pendekatan **unsupervised learning (clustering)** pada data ekonomi regional

## Dataset

- **Sumber**: Badan Pusat Statistik (BPS) Indonesia
- **Jenis Data**: Data panel
- **Unit Analisis**: Provinsi di Indonesia
- **Periode**: 2015 – 2023 (tahunan)

### Variabel Utama:

- Penanaman Modal Asing (PMA)
- Penanaman Modal Dalam Negeri (PMDN)
- Komponen PDRB:
  - Konsumsi Rumah Tangga
  - Konsumsi Pemerintah
  - Konsumsi LNPRT
  - Pembentukan Modal Tetap Bruto
  - Perubahan Inventori
  - Net Ekspor
- Produk Domestik Regional Bruto (PDRB)
- Persentase tenaga kerja formal
- Nilai tambah industri manufaktur per kapita
- Indeks Pembangunan Manusia (IPM)

## Methodology

1. **Exploratory Data Analysis (EDA)**
   - Analisis karakteristik awal data
   - Identifikasi anomali dan distribusi variabel

2. **Data Preprocessing**
   - Pembersihan data
   - Penyesuaian format dan skala data

3. **Clustering**
   - Pendekatan _unsupervised learning_
   - Algoritma: **K-Means Clustering**
   - Tujuan: mengelompokkan provinsi berdasarkan kemiripan indikator ekonomi
