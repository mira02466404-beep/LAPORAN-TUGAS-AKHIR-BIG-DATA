# Implementasi Pemrosesan Terdistribusi PySpark untuk Identifikasi Produk Terlaris di Marketplace Berdasarkan Data Transaksi Skala Besar

## Anggota Kelompok
| Nama | NIM | Peran |
|---|---|---|
| Fani Fanila | 231011046 | Ketua: koordinasi, spreadsheet, lapor ke dosen |
| Aziza | 241011011 | Data engineer: unduh data, pembersihan, deduplikasi |
| Samira | 241011036 | Pipeline: agregasi produk, merek, dan kategori |
| Andi Firman Asrida | 231011082 | Benchmark: uji CSV vs Parquet dan partisi |
| Kevin Yhance K | 231011112 | Dokumentasi: README, laporan, foto/video |

## Tujuan
- Mengidentifikasi produk, merek, dan kategori terlaris dengan PySpark.
- Membandingkan waktu eksekusi CSV dan Parquet pada beberapa jumlah shuffle partisi.

## Dataset
- Sumber: [eCommerce behavior data from multi category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) (Kaggle)
- File: `2019-Oct.csv`, sekitar 5,28 GB (hasil pengukuran di notebook)
- "Transaksi" diambil dari baris dengan `event_type = purchase`
- Dataset tidak disertakan di repository karena ukurannya besar

## Lingkungan
Google Colab, PySpark (mode lokal, satu mesin).

## Cara Menjalankan
1. Buka file `.ipynb` di Google Colab.
2. Pilih **Runtime > Jalankan semua**.
3. Jika Kaggle meminta login, simpan token di Colab Secrets. Jangan menulis token di kode.

## Alur Pipeline
1. Unduh dataset dengan `kagglehub`
2. Baca CSV dengan skema yang ditentukan (43 partisi saat dibaca)
3. Saring event `purchase`
4. Isi `brand` dan `category_code` yang kosong dengan "tidak diketahui"
5. Agregasi per produk, merek, dan kategori
6. Konversi ke Parquet dan uji performa
7. Periksa dan buang duplikat pada data pembelian, lalu hitung ulang agregasi

## Pembersihan Data
| Keterangan | Jumlah baris |
|---|---|
| Pembelian sebelum deduplikasi | 742.849 |
| Pembelian setelah deduplikasi | 742.773 |
| Duplikat dibuang (sekitar 0,01%) | 76 |

Duplikat adalah baris yang sama persis di semua kolom.

## Hasil Analisis (Oktober 2019, setelah deduplikasi)
Satuan nilai mengikuti harga pada dataset.

### 10 Produk Terlaris
| No | ID Produk | Merek | Kategori | Terjual | Total Nilai |
|---|---|---|---|---|---|
| 1 | 1004856 | samsung | electronics.smartphone | 28.938 | 3.798.168,71 |
| 2 | 1004767 | samsung | electronics.smartphone | 21.804 | 5.430.222,72 |
| 3 | 1004833 | samsung | electronics.smartphone | 12.697 | 2.184.501,96 |
| 4 | 1005115 | apple | electronics.smartphone | 12.541 | 12.404.835,95 |
| 5 | 4804056 | apple | electronics.audio.headphone | 12.379 | 1.989.706,86 |
| 6 | 1004870 | samsung | electronics.smartphone | 10.615 | 3.027.098,05 |
| 7 | 1002544 | apple | electronics.smartphone | 10.547 | 4.854.785,55 |
| 8 | 1004249 | apple | electronics.smartphone | 9.089 | 6.729.380,83 |
| 9 | 1004836 | samsung | electronics.smartphone | 7.689 | 1.761.002,50 |
| 10 | 1005105 | apple | electronics.smartphone | 7.293 | 10.239.248,68 |

### 10 Merek Terlaris
| Merek | Terjual | Total Nilai |
|---|---|---|
| samsung | 172.878 | 46.402.037,35 |
| apple | 142.858 | 111.199.495,70 |
| tidak diketahui | 58.210 | 8.539.747,08 |
| xiaomi | 56.609 | 9.192.640,24 |
| huawei | 23.499 | 4.883.104,73 |
| lucente | 11.576 | 3.123.438,96 |
| oppo | 10.887 | 2.412.033,98 |
| cordiant | 10.551 | 517.641,21 |
| lg | 8.725 | 3.387.360,91 |
| acer | 6.880 | 3.575.715,69 |

### 10 Kategori Terlaris
| Kategori | Terjual | Total Nilai |
|---|---|---|
| electronics.smartphone | 337.979 | 157.033.913,97 |
| tidak diketahui | 173.411 | 22.922.165,08 |
| electronics.audio.headphone | 30.501 | 3.538.807,17 |
| electronics.video.tv | 21.561 | 8.422.119,38 |
| electronics.clocks | 17.903 | 4.817.089,04 |
| appliances.kitchen.washer | 16.146 | 4.658.223,46 |
| computers.notebook | 15.588 | 8.978.883,42 |
| appliances.environment.vacuum | 12.378 | 1.716.425,41 |
| appliances.kitchen.refrigerators | 11.218 | 3.830.077,01 |
| electronics.tablet | 5.602 | 1.610.917,41 |

### Temuan Utama
- Samsung paling banyak terjual, tetapi nilai penjualan Apple lebih dari dua kali lipat Samsung.
- Smartphone adalah kategori terlaris.

## Hasil Benchmark
Median dari 3 kali pengujian, dalam detik. Adaptive Query Execution dimatikan. Pengujian dilakukan pada data sebelum deduplikasi, sama untuk kedua format.

| Shuffle partisi | CSV | Parquet |
|---|---|---|
| 8 | 74,52 | 3,57 |
| 32 | 63,72 | 2,53 |
| 100 | 63,40 | 4,33 |
| 200 | 63,94 | 3,73 |

Parquet sekitar 15 sampai 25 kali lebih cepat daripada CSV pada jumlah partisi yang sama. Kemungkinan penyebabnya adalah penyimpanan berbasis kolom dan kompresi, sehingga data yang dibaca lebih sedikit. Pada pengujian ini, format file jauh lebih berpengaruh daripada jumlah shuffle partisi.

## Keterbatasan
- 173.411 pembelian tidak memiliki kategori dan 58.210 tidak memiliki merek.
- Baris yang dianggap duplikat bisa saja merupakan pembelian lebih dari satu unit pada waktu yang sama.
- Pengujian hanya diulang 3 kali dengan urutan tetap.
- Berjalan di satu mesin, belum di cluster multi-server.
- Waktu konversi CSV ke Parquet belum diukur.
- Pengaruh caching belum diuji.
