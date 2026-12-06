# BMKG Seismic Data Mining (1998–2024)

Eksplorasi pola spasial-temporal dan deteksi kejadian gempa dengan **DBSCAN spasial**, **ST-DBSCAN**, dan **Isolation Forest** pada katalog gempa BMKG periode 1998–2024.

### Peta sebaran episenter

Notebook menampilkan satu peta geografis Indonesia dengan seluruh titik episenter valid pada awal tahap EDA (setelah preprocessing dan sebelum grafik tren/distribusi). Peta menggunakan garis pantai/batas negara Basemap dan simbol titik seragam.

## Tujuan

1. Mendeskripsikan karakteristik kejadian berdasarkan waktu, lokasi, magnitudo, dan kedalaman.
2. Membandingkan klaster berbasis kedekatan spasial (DBSCAN) dengan kedekatan spasial-temporal (ST-DBSCAN).
3. Mengidentifikasi observasi yang tidak biasa menggunakan Isolation Forest.
4. Menggabungkan hasil clustering dan deteksi anomali untuk interpretasi eksploratif aktivitas seismik.

## Data

Sumber: *Indonesian Earthquake Catalog (BMKG), 1998–2024*.

Arsip ZIP yang digunakan memuat:
- `BMKG_Earthquake_Catalog.csv`
- `RC_Boundaries.csv`
- `README.txt`

Kolom utama katalog: Event ID, Date, Time (UTC), Latitude, Longitude, Magnitude, Mag Type, Depth (km), Source, dan Source Event ID. Sistem koordinat WGS84; waktu menggunakan UTC.

**Jumlah 217.807 kejadian** tercantum pada materi presentasi proyek. Notebook menghitung ulang jumlah aktual dan jumlah setelah pembersihan. Jangan menyalin angka presentasi sebagai jumlah observasi akhir tanpa memeriksa hasil preprocessing.

## Metodologi

### 1. Haversine dan satuan radian

Jarak Euclidean pada derajat lintang/bujur tidak digunakan. Urutan koordinat adalah `[latitude, longitude]`, kemudian dikonversi:

```python
coords_rad = np.radians(df[["latitude", "longitude"]].to_numpy())
eps_rad = eps_km / 6371.0088
```

BallTree memakai `metric="haversine"`. Jarak keluaran Haversine dalam radian; perkalian dengan 6371.0088 mengubahnya menjadi kilometer.

### 2. DBSCAN spasial

DBSCAN membentuk klaster dari kepadatan titik berdasarkan `eps` (km) dan `min_samples`. Titik yang tidak memenuhi struktur kepadatan diberi label `-1` (noise). Noise bukan sinonim gempa berbahaya.

### 3. ST-DBSCAN

Implementasi ST-DBSCAN menggunakan dua syarat tetangga sekaligus:
- jarak Haversine antar-episenter tidak melebihi `eps_spatial`;
- selisih waktu absolut tidak melebihi `eps_temporal`.

Kedua syarat harus terpenuhi. Pada notebook ini magnitudo tidak digunakan sebagai dimensi kedekatan. Parameter spasial dalam km dikonversi ke radian; parameter temporal dinyatakan dalam hari.

### 4. Isolation Forest dan temporal holdout

Dua skema fitur dibandingkan:
- magnitudo + kedalaman;
- lintang + bujur + magnitudo + kedalaman.

Split kronologis:
- train: 1998–2018;
- validasi: 2019–2021;
- test: 2022–2024.

Model hanya di-fit pada train. Skor pada validasi/test menguji kestabilan distribusi skor, bukan akurasi klasifikasi, karena tidak tersedia label anomali ground-truth.

### 5. Evaluasi clustering

F1-micro tidak digunakan karena tidak ada label kelas aktual. Evaluasi meliputi:
- Silhouette Score berbasis jarak Haversine pada sampel anggota klaster;
- Davies–Bouldin Index dan Calinski–Harabasz pada proyeksi koordinat ECEF dalam kilometer;
- jumlah klaster dan rasio noise;
- uji sensitivitas `eps` dan `min_samples`;
- profil magnitudo, kedalaman, rentang waktu, dan wilayah dominan.

Metrik internal tidak menentukan kebenaran geologi. Hasil harus dibaca bersama peta, stabilitas parameter, dan konteks seismologi.

## Pemetaan wilayah

`RC_Boundaries.csv` berisi kode RC dan kotak batas koordinat. README dataset menjelaskan RC sebagai wilayah operasional pemrosesan BMKG, bukan batas administratif. Notebook memetakan setiap anggota klaster ke kode RC, lalu menghitung RC dan zona geografis yang paling sering muncul sebagai wilayah dominan. Batas lintang pada beberapa baris file sumber tidak tersusun menaik; notebook menormalkan pasangan batas sebelum pencocokan. Notebook juga menggunakan kotak geografis indikatif untuk label seperti Sumatra Barat, Sulawesi, atau Laut Banda. Label geografis tersebut bukan poligon geologi resmi; klaster yang melintasi beberapa wilayah harus diperiksa secara spasial.

## Cara menjalankan di Google Colab

1. Buka `notebooks/bmkg_seismic_data_mining.ipynb` di Google Colab.
2. Pilih **Runtime → Run all**.
3. Unggah arsip ZIP dataset ketika diminta.
4. Pastikan runtime memiliki RAM yang cukup. Clustering full-data dapat memerlukan waktu; untuk uji awal, ubah `USE_FULL_DATA = False`.
5. Tinjau K-distance plot, sensitivitas parameter, dan rasio noise sebelum menetapkan parameter final.
6. Notebook menghasilkan `hasil_analisis_gempa_bmkg.zip` berisi tabel CSV, grafik PNG, dan metadata.

## Struktur repositori

```text
bmkg-seismic-data-mining/
├── data/
│   ├── raw/                 # Arsip ZIP; tidak di-commit
│   └── processed/           # Data bersih; tidak di-commit
├── notebooks/
│   └── bmkg_seismic_data_mining.ipynb
├── outputs/
│   ├── figures/
│   └── tables/
├── reports/
│   ├── draft_laporan.md
│   └── infografis_wireframe.md
├── src/
├── .gitignore
├── requirements.txt
└── README.md
```

## Ringkasan hasil

Hasil numerik final belum ditulis di README ini karena harus dihasilkan dari eksekusi notebook pada arsip yang sama dan konfigurasi parameter yang disepakati. Setelah notebook dijalankan, isi ringkasan berikut berdasarkan file output:
- jumlah baris mentah dan bersih;
- jumlah klaster dan rasio noise DBSCAN;
- jumlah klaster dan rasio noise ST-DBSCAN;
- nilai Silhouette Haversine, Davies–Bouldin, dan Calinski–Harabasz;
- parameter yang dipilih dan alasan pemilihannya;
- profil klaster utama dan RC/zona geografis dominan;
- stabilitas skor Isolation Forest pada validasi dan test.

## Batasan interpretasi

- Katalog observasi dipengaruhi kelengkapan jaringan sensor, perubahan prosedur, dan ambang deteksi.
- Tipe magnitudo yang berbeda tidak otomatis sebanding.
- Noise DBSCAN bukan label bahaya.
- Skor Isolation Forest bukan probabilitas gempa besar.
- Clustering tidak memprediksi waktu, lokasi, atau magnitudo gempa berikutnya.
- Kotak RC dan zona geografis indikatif bukan batas tektonik atau administratif presisi.

## Lisensi dan atribusi data

Ikuti lisensi dataset yang disertakan pada README sumber (CC BY 4.0) dan cantumkan atribusi BMKG sesuai ketentuan sumber data.
