Tentu, Tomi! Ini adalah versi laporan praktikum yang telah disesuaikan menjadi sangat profesional, rapi, dan menggunakan struktur akademis yang formal tanpa mengubah esensi penjelasan analitiknya sedikit pun.

---

## LAPORAN PRAKTIKUM: ANALISIS PERFORMA PENJUALAN E-COMMERCE

**Nama:** Tomi Firdaus

**Kelas:** XI RPL 6

**No. Absen:** 32

**Asal Sekolah:** SMK Telkom Malang

---

### 1. Tujuan Praktikum

Praktikum ini bertujuan untuk mengevaluasi parameter kunci dalam performa komersial platform *e-commerce*, yang dijabarkan melalui poin-poin berikut:

* **Analisis Korelasi:** Menguji hubungan kausalitas dan signifikansi antara besaran alokasi biaya iklan (*ad budget*) terhadap volume total penjualan.
* **Evaluasi Efisiensi Kategori:** Mengidentifikasi kategori produk yang menghasilkan profitabilitas paling optimal relatif terhadap investasi modal periklanan.
* **Segmentasi Pelanggan:** Menentukan kelompok pelanggan dengan loyalitas tertinggi berdasarkan metrik skor RFM (*Recency, Frequency, Monetary*) sebagai basis data program retensi pelanggan.
* **Identifikasi Produk Underperformer:** Melacak produk kategori premium (harga tinggi) yang memiliki tingkat penetrasi pasar rendah (volume penjualan minim).
* **Pengujian Hipotesis:** Melakukan validasi statistik mengenai dampak anggaran periklanan di atas nilai median terhadap peningkatan angka penjualan secara signifikan.

### 2. Data Wrangling (Pembersihan Data)

Untuk menjamin validitas, integritas, dan reliabilitas data sebelum dianalisis, tahapan pengolahan data yang dilakukan meliputi:

* **Imputasi Missing Values:** Menangani kekosongan data pada kolom `Total_Sales` melalui perhitungan matematis formula sintaks: `Quantity * Price_Per_Unit`.
* **Transformasi Tipe Data:** Mengonversi tipe data pada kolom `Order_Date` ke dalam format *datetime* guna memfasilitasi visualisasi tren penjualan berbasis temporal (bulanan).
* **Standardisasi Tipe Data:** Memastikan variabel `Ad_Budget` dan harga produk berada dalam format numerik (*float/int*) untuk menghindari kegagalan komputasi pada proses kalkulasi statistik.

### 3. Insights (Hasil Analisis)

Berdasarkan pemrosesan data menggunakan library analisis data pada Python, diperoleh temuan ilmiah sebagai berikut:

* **Analisis Heatmap Korelasi:** Representasi grafis menunjukkan adanya korelasi positif yang signifikan antara anggaran periklanan dan pendapatan. Peningkatan investasi pada sektor iklan linear dengan pertumbuhan kurva penjualan.
* **Efisiensi Kategori (Bar Chart):** Hasil visualisasi menunjukkan kategori seperti Gadget memiliki tingkat efisiensi konversi tertinggi, mampu menghasilkan *revenue* besar dengan penyerapan anggaran iklan yang relatif minimal.
* **Identifikasi Matriks (Scatter Plot):** Terdeteksi anomali pada beberapa komoditas produk berharga tinggi yang mengalami stagnasi penjualan, mengindikasikan perlunya penyesuaian strategi pasar atau *pricing*.
* **Hasil Pengujian Hipotesis:** Komparasi empiris antara kelompok anggaran iklan kategori "High" dan "Low" menunjukkan deviasi rata-rata pendapatan yang signifikan. Kelompok dengan anggaran tinggi mendominasi perolehan profit, membuktikan bahwa iklan merupakan variabel stimulan utama dalam *revenue generation*.

### 4. Recommendation (Rekomendasi Strategis)

Merujuk pada hasil analisis di atas, rekomendasi strategis yang diusulkan kepada pihak manajemen adalah:

* **Optimalisasi Anggaran Makro:** Mengalihkan dan memprioritaskan distribusi anggaran periklanan pada kategori produk yang memiliki rasio efisiensi dan pengembalian investasi (ROI) tertinggi.
* **Evaluasi Kebijakan Pricing:** Menerapkan strategi harga dinamis (*dynamic pricing*) atau program penetrasi pasar (promo/diskon) pada produk *underperformer* untuk meminimalisasi risiko *dead stock* di gudang.
* **Program Loyalitas Tersegmentasi:** Memberikan apresiasi eksklusif berupa sistem poin atau insentif *voucher* yang ditargetkan khusus untuk klaster pelanggan kategori *Champions*.
* **Skalabilitas Kampanye Iklan:** Merekomendasikan peningkatan anggaran periklanan secara terukur dan simultan, dengan tetap mempertahankan pengawasan performa (*monitoring*) berkala di setiap lini kategori.
