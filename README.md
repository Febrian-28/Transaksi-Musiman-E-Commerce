# Analisis Data Penjualan E-Commerce Indonesia

## 1. Deskripsi Proyek

Proyek ini berisi implementasi analisis data penjualan *e-commerce* di Indonesia untuk mengamati tren transaksi, performa penjualan, serta pola belanja konsumen berdasarkan data historis.

Tahapan utama yang dilakukan adalah membaca data transaksi, melakukan pembersihan dan prapemrosesan data, menjalankan analisis data eksploratif (*Exploratory Data Analysis*/EDA), serta menyusun visualisasi untuk mengekstrak *insight* bisnis. Hasil analisis dievaluasi dari sisi kinerja penjualan, kategori produk, dan perilaku pelanggan.

Analisis utama dijalankan melalui notebook:

`Analisis_Penjualan_Ecommerce.ipynb` *(sesuaikan dengan nama file notebook atau skrip pada proyek)*

Notebook disusun mengikuti tahapan analisis berikut:

1. Pengumpulan dan pembacaan dataset penjualan *e-commerce*.
2. Pembersihan data (*data cleaning*) dan penanganan nilai kosong atau duplikat.
3. Transformasi data dan penyesuaian tipe data (seperti format tanggal dan angka).
4. Analisis statistik deskriptif terhadap variabel utama.
5. Analisis tren penjualan berdasarkan waktu, kategori produk, dan wilayah/metode pembayaran.
6. Visualisasi data menggunakan grafik dan diagram.
7. Penyimpanan ringkasan hasil analisis dan grafik keluaran.
8. Penarikan kesimpulan dan rekomendasi berbasis data.

## 2. Tujuan

Tujuan proyek analisis ini adalah:

- Mengidentifikasi tren penjualan *e-commerce* dari waktu ke waktu.
- Mengetahui kategori produk atau item dengan performa penjualan tertinggi dan terendah.
- Menganalisis pola belanja konsumen berdasarkan variabel transaksi yang tersedia pada dataset.
- Menyajikan ringkasan data dalam bentuk tabel dan visualisasi yang mudah dipahami.
- Menghasilkan *insight* yang dapat digunakan sebagai dasar evaluasi performa penjualan.

## 3. Dataset

### Sumber dataset

Dataset yang digunakan dalam proyek ini diperoleh dari Kaggle:

- **Nama Dataset:** Indonesia E-Commerce Sales
- **Tautan Resmi:** [https://www.kaggle.com/datasets/zkyfauzi/indonesia-ecommerce-sales](https://www.kaggle.com/datasets/zkyfauzi/indonesia-ecommerce-sales)

### Struktur dan isi dataset

Dataset perlu diunduh terlebih dahulu dari tautan Kaggle di atas, kemudian diletakkan di dalam folder `data/` pada direktori utama proyek.

Secara umum, dataset berisi catatan transaksi penjualan *e-commerce* dalam format CSV yang mencakup informasi seperti detail pesanan, produk, jumlah pembelian, harga, serta waktu transaksi.

| Komponen | Keterangan |
|---|---|
| Format file | CSV (`.csv`) |
| Lokasi penyimpanan lokal | `data/` |
| Penggunaan | Sumber data utama untuk EDA dan visualisasi |

*Catatan: Pastikan nama file CSV dan nama kolom yang dipanggil di dalam notebook sudah disesuaikan dengan isi file hasil unduhan dari Kaggle.*

## 4. Metode dan Alur Pengolahan

### 4.1 Pengumpulan data

Program membaca file dataset dari folder `data/` menggunakan library Pandas untuk diperiksa struktur kolom, jumlah baris, dan tipe datanya.

### 4.2 Pembersihan dan prapemrosesan data

Pada tahap ini dilakukan pemeriksaan terhadap:

- Nilai kosong (*missing values*) dan data duplikat.
- Kesesuaian tipe data, terutama konversi kolom tanggal menjadi format `datetime` dan kolom nominal menjadi tipe numerik.
- Pembuatan fitur turunan jika diperlukan (misalnya bulan, tahun, atau total pendapatan per transaksi).

### 4.3 Analisis data eksploratif (EDA)

Data yang telah bersih dianalisis untuk melihat distribusi, agregasi, dan korelasi antarvariabel. Fokus analisis meliputi:

- Total pendapatan dan volume transaksi secara keseluruhan maupun periodik.
- Perbandingan performa antar kategori produk.
- Pola distribusi transaksi berdasarkan karakteristik pelanggan atau wilayah.

### 4.4 Visualisasi data

Hasil agregasi data divisualisasikan menggunakan Matplotlib dan Seaborn dalam bentuk grafik garis (*line chart*), diagram batang (*bar chart*), atau peta panas (*heatmap*) agar pola dan anomali data lebih mudah diamati.

## 5. Struktur Folder

Struktur utama direktori proyek yang disarankan:

```text
analisis-ecommerce-indonesia/
├── Analisis_Penjualan_Ecommerce.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── ... (file CSV dataset dari Kaggle)
└── results/
    ├── ... (tabel ringkasan CSV)
    └── ... (gambar hasil visualisasi PNG)
```

Folder `data/` digunakan untuk menyimpan dataset mentah dari Kaggle, sedangkan folder `results/` digunakan untuk menyimpan keluaran berupa tabel ringkasan dan gambar visualisasi yang dihasilkan oleh notebook.

## 6. Perangkat dan Library

Proyek ini menggunakan Python (disarankan versi 3.8 ke atas) beserta beberapa library berikut:

| Library | Kegunaan |
|---|---|
| Pandas | Membaca, membersihkan, mengolah, dan mengagregasi data tabular |
| NumPy | Operasi array dan perhitungan numerik |
| Matplotlib | Membuat dan menyimpan grafik visualisasi dasar |
| Seaborn | Membuat visualisasi statistik yang lebih informatif |
| Jupyter Notebook | Menjalankan analisis dan dokumentasi kode secara interaktif |

## 7. Panduan Menjalankan Program

### Langkah 1 — Siapkan folder proyek

Clone repositori ini ke komputer lokal, lalu masuk ke direktori proyek:

```bash
git clone https://github.com/username-kamu/nama-repo.git
cd nama-repo
```

Unduh dataset dari Kaggle dan letakkan file CSV ke dalam folder `data/`.

### Langkah 2 — Siapkan lingkungan Python

Disarankan menggunakan lingkungan virtual (*virtual environment*) agar library proyek tidak bercampur dengan proyek Python lainnya.

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux atau macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Langkah 3 — Pasang library

Jalankan perintah berikut pada terminal untuk memasang dependensi:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Atau, jika file `requirements.txt` sudah tersedia di repositori:

```bash
pip install -r requirements.txt
```

### Langkah 4 — Jalankan Jupyter Notebook

Pastikan terminal berada di dalam folder utama proyek, kemudian jalankan:

```bash
jupyter notebook
```

Setelah halaman Jupyter terbuka di browser, buka file notebook utama (`Analisis_Penjualan_Ecommerce.ipynb`). Notebook juga dapat dijalankan melalui Visual Studio Code dengan ekstensi Python dan Jupyter.

### Langkah 5 — Jalankan analisis

Jalankan seluruh sel notebook secara berurutan dari atas ke bawah menggunakan menu **Run All** atau menekan **Shift + Enter** pada setiap sel. Pastikan alamat (*path*) file dataset di dalam kode sudah mengarah ke file yang ada di folder `data/`.

### Langkah 6 — Periksa hasil

Setelah seluruh sel selesai dijalankan, periksa keluaran visualisasi pada notebook serta file ringkasan atau gambar yang tersimpan di folder `results/`.

## 8. Hasil yang Dihasilkan

Secara umum, proses analisis ini menghasilkan:

1. Ringkasan statistik deskriptif dataset penjualan *e-commerce*.
2. Laporan pembersihan data (jumlah data duplikat atau nilai kosong yang ditangani).
3. Grafik tren penjualan berdasarkan periode waktu.
4. Grafik perbandingan performa kategori produk atau segmen transaksi.
5. File visualisasi (PNG) dan tabel ringkasan (CSV) yang dapat digunakan untuk pelaporan.

## 9. Catatan Penggunaan dan Batasan

- Dataset tidak disertakan secara langsung di dalam repositori ini dan harus diunduh secara mandiri dari Kaggle.
- Pastikan struktur folder dan nama file CSV sesuai dengan yang tertulis pada kode sebelum menjalankan notebook.
- Hasil analisis sangat bergantung pada kelengkapan dan kebersihan data yang tersedia pada dataset sumber.
- Interpretasi tren penjualan perlu mempertimbangkan konteks periode waktu data dan tidak serta-merta digeneralisasi ke kondisi pasar saat ini tanpa data terbaru.

## 10. Penutup

Proyek ini disusun untuk mempelajari dan mempraktikkan proses analisis data penjualan *e-commerce* mulai dari pembersihan data hingga visualisasi. Hasil yang diperoleh diharapkan dapat memberikan gambaran yang jelas mengenai performa transaksi serta pola belanja konsumen pada dataset yang digunakan.
