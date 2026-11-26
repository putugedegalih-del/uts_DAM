
# UTS Data Acquisition & Management
## Analisis Data Pariwisata Bali

### Identitas
- Nama: I Putu Gede Galih Mahesa Putra
- NIM: 2501010135
- Program Studi: Informatika
- Kelas: F

### 1. Deskripsi Proyek
Proyek ini membahas pengumpulan dan pengelolaan
data pariwisata Bali menggunakan tiga sumber data,
yaitu dataset BPS, API Open-Meteo, dan web scraping
website Dinas Pariwisata Kota Denpasar.

### 2. Sumber Data

**A. Dataset BPS**
- Sumber: BPS Provinsi Bali
- URL:
https://bali.bps.go.id/id/statistics-table/1/MjkjMQ%3D%3D/banyaknya-wisatawan-domestik-bulanan-ke-bali-2004-2021.html
- Metode: Pengunduhan dataset CSV.
- Periode: 2004–2025.
- Lisensi: Mengikuti syarat dan ketentuan penggunaan BPS.

**B. API Open-Meteo**
- Sumber: Open-Meteo Historical Weather API
- URL:
https://archive-api.open-meteo.com/v1/archive
- Lokasi: Denpasar, Bali.
- Periode: 1 Januari–15 Februari 2025.
- Metode: Python Requests.
- Parameter: Suhu rata-rata, curah hujan, dan kecepatan angin maksimum.
- Lisensi: Creative Commons Attribution 4.0 International (CC BY 4.0).
- Atribusi: Data cuaca dari Open-Meteo.

**C. Web Scraping**
- Sumber: Dinas Pariwisata Kota Denpasar.
- URL: https://denpasartourism.com/id
- Metode: Python Requests dan BeautifulSoup.
- Data yang diambil: Nama destinasi dan URL detail.
- Jumlah data: 9 destinasi.
- robots.txt diperiksa sebelum scraping.
- Jeda permintaan: 2 detik.
- Ketentuan khusus scraping belum dapat dipastikan.

### 3. Struktur Folder

- data/raw: Menyimpan data mentah.
- data/processed: Menyimpan data hasil pengolahan.
- metadata: Menyimpan catatan provenance.
- docs: Menyimpan Data Ethics Checklist.

### 4. Keterangan Kolom

**Dataset BPS**
- Tahun: Tahun pencatatan.
- Bulan: Bulan pencatatan.
- Jumlah_Wisatawan: Jumlah kunjungan wisatawan domestik.
- Urutan_Bulan: Nomor urut bulan.

**Dataset Cuaca**
- Tanggal: Tanggal pengamatan.
- Suhu_Rata_Rata: Suhu rata-rata harian (°C).
- Curah_Hujan: Curah hujan harian (mm).
- Kecepatan_Angin_Maksimum: Kecepatan angin maksimum harian (km/jam).

**Dataset Scraping**
- Nama_Destinasi: Nama tempat wisata.
- URL_Detail: Tautan halaman detail destinasi.

### 5. Hasil Integrasi Data
Dataset BPS dan Open-Meteo digabungkan menggunakan
kolom Tahun dan Bulan sebagai kunci penggabungan.
Hasilnya terdiri dari 2 baris dan 7 kolom.
Pemeriksaan menunjukkan tidak terdapat baris duplikat.

### 6. Etika Pengumpulan Data
- Sumber dan URL data dicatat.
- Lisensi diperiksa sesuai sumber.
- robots.txt diperiksa sebelum scraping.
- Data yang dikumpulkan tidak mencakup PII.
- Pengumpulan dibatasi pada informasi destinasi publik.
- Permintaan web diberi jeda 2 detik.
- Ketentuan khusus scraping website belum dapat dipastikan.

### 7. Cara Menjalankan Ulang
1. Buka notebook UTS_DAM_Pariwisata_Bali.ipynb.
2. Jalankan sel secara berurutan.
3. Pastikan koneksi internet tersedia untuk pengambilan data API dan scraping.
4. Pastikan folder data, metadata, dan docs dibuat.
5. Periksa kembali hasil pengumpulan dan pengolahan data.
