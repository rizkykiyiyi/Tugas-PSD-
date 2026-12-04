# Preprocessing Data Transaksi POS 2024-2025

Proyek ini membersihkan data transaksi POS dari missing value, lalu melakukan encoding dan scaling agar data siap dipakai untuk pemodelan machine learning.

## Dataset
- File: `paket_a_transaksi_pos_2024_2025.csv`
- Jumlah data: 5.030 baris, 9 kolom
- Kolom: `id_transaksi`, `tanggal`, `kode_gerai`, `kode_kasir`, `kode_produk`, `jumlah`, `harga_satuan`, `diskon_persen`, `status`

## Tahapan

### 1. Penanganan Missing Value
Hanya kolom `kode_kasir` yang memiliki missing value (261 baris, sekitar 5,2%). Karena kolom ini bertipe kategorikal, nilai yang kosong diisi dengan **modus** (kasir yang paling sering muncul). Rata-rata atau median tidak dapat dipakai untuk data kategorikal. Setelah diisi, tidak ada missing value tersisa.

### 2. Konversi Tipe Data
Kolom `harga_satuan` awalnya bertipe teks dengan format campuran (contoh: `7500,00` dan `13.000`). Kolom ini diubah menjadi angka agar bisa di-scaling.

### 3. Encoding
- **One-hot encoding** pada `kode_gerai` (12 kategori) dan `status` (3 kategori), karena jumlah kategorinya sedikit.
- **Frequency encoding** pada `kode_kasir` (40 kategori) dan `kode_produk` (216 kategori), yaitu mengganti kategori dengan proporsi kemunculannya. Metode ini dipilih agar jumlah kolom tidak membengkak seperti pada one-hot.
- Kolom `id_transaksi` dan `tanggal` dihapus karena tidak dipakai sebagai fitur model.

### 4. Penanganan Outlier pada `jumlah`
Sebagian nilai `jumlah` tidak wajar: ada yang negatif dan ada 12 baris bernilai di atas 100 (maksimum 2.375), padahal data normalnya berkisar 1 sampai 12. Nilai negatif diubah menjadi positif, dan nilai di atas 100 diganti dengan median. Tahap ini dilakukan sebelum scaling karena outlier akan membuat standar deviasi membesar sehingga hasil scaling tidak bermakna.

### 5. Scaling
Kolom numerik (`jumlah`, `harga_satuan`, `diskon_persen`, `kode_kasir`, `kode_produk`) di-scaling dengan **StandardScaler**, sehingga setiap kolom memiliki rata-rata 0 dan standar deviasi 1. Ini mencegah kolom berskala besar (seperti `harga_satuan`) mendominasi kolom berskala kecil.

## Hasil
- Data akhir: 5.030 baris x 20 kolom
- Tidak ada missing value
- Semua kolom berupa angka
- Disimpan sebagai `data_siap_model.csv`

## Cara Menjalankan
1. Unggah `paket_a_transaksi_pos_2024_2025.csv` ke Google Colab.
2. Jalankan seluruh sel secara berurutan dari atas (**Runtime → Run all**).
3. Hasil tersimpan di `data_siap_model.csv`.

## Library
`pandas`, `scikit-learn`
