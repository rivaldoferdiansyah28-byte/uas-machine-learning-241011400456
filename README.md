# TUGAS UAS MACHINE LEARNING
## K-Means Clustering, PCA + K-Means, dan Q-Learning

### Identitas Mahasiswa
- **Nama:** Rivaldo Ferdiansyah
- **NIM:** 241011400456
- **Kelas:** Reg B
- **Random State:** 56

---

## Ringkasan Hasil

### A. K-Means Clustering – Data Pelanggan Kedai Kopi

Dataset `Kopi_Data.csv` berisi **120 data pelanggan** dengan dua fitur, yaitu `Kunjungan` dan `Belanja`.

- Rata-rata kunjungan: **13,125 kali**.
- Rata-rata belanja: **Rp63,925 ribu** per kunjungan.
- Data distandardisasi menggunakan StandardScaler agar kedua fitur memiliki skala yang sebanding.
- Pengujian 10 inisialisasi K-Means menunjukkan inertia berbeda-beda. Model terbaik memiliki inertia **23,691**.
- Berdasarkan elbow dan silhouette score, jumlah cluster yang dipilih adalah **K = 4** dengan silhouette score **0,6325**.

#### Profil Cluster Pelanggan

| Cluster | Rata-rata Kunjungan | Rata-rata Belanja (ribu Rp) | Jumlah | Nama Segmen |
|---|---:|---:|---:|---|
| 0 | 4,47 | 47,37 | 30 | Pelanggan kasual hemat |
| 1 | 13,87 | 75,81 | 31 | Pelanggan loyal premium |
| 2 | 10,33 | 121,79 | 24 | Pelanggan sesekali bernilai tinggi |
| 3 | 21,80 | 27,91 | 35 | Pelanggan rutin hemat |

**Usulan promosi:**
- Cluster 0: promo happy hour atau diskon kunjungan.
- Cluster 1: paket bundling dan upselling menu premium.
- Cluster 2: voucher menu favorit bernilai tinggi.
- Cluster 3: kartu loyalitas atau bonus kunjungan.

#### Prediksi Pelanggan Baru

| Pelanggan | Kunjungan | Belanja | Cluster |
|---|---:|---:|---|
| P1 | 25 | 30 | 3 |
| P2 | 3 | 50 | 0 |
| P3 | 11 | 125 | 2 |
| P4 | 15 | 72 | 1 |
| P5 | 8 | 95 | 2 |

Pelanggan **P5** merupakan pelanggan yang paling meragukan karena selisih dua jarak centroid terdekat hanya sekitar **0,1689**. Artinya, karakteristik P5 berada di antara dua kelompok sehingga kedai kopi dapat mempertimbangkan perilaku pembelian berikutnya sebelum menentukan promosi khusus.

---

### B. PCA + K-Means – Data Smartphone

Dataset `Smartphone_Data.csv` memiliki **120 smartphone dan 7 fitur**, yaitu Harga, RAM, Storage, Kamera, Baterai, Berat, dan Layar.

#### Korelasi Fitur

Pasangan fitur dengan korelasi cukup kuat (nilai absolut ≥ 0,50) antara lain:

| Pasangan Fitur | Korelasi |
|---|---:|
| Harga – RAM | 0,782 |
| Harga – Storage | 0,651 |
| Harga – Kamera | 0,546 |
| RAM – Storage | 0,778 |
| RAM – Kamera | 0,547 |
| Baterai – Berat | 0,672 |
| Baterai – Layar | 0,634 |
| Berat – Layar | 0,520 |

Korelasi menunjukkan adanya fitur yang bergerak bersama. PCA dapat merangkum variasi bersama tersebut menjadi komponen baru dan mengurangi redundansi fitur.

#### Explained Variance PCA

| Komponen | Explained Variance | Kumulatif |
|---|---:|---:|
| PC1 | 44,52% | 44,52% |
| PC2 | 34,43% | 78,95% |
| PC3 | 6,86% | 85,81% |
| PC4 | 5,43% | 91,24% |
| PC5 | 4,60% | 95,84% |
| PC6 | 2,28% | 98,12% |
| PC7 | 1,88% | 100,00% |

Dibutuhkan **3 komponen** untuk mempertahankan minimal 80% informasi. Dua komponen mempertahankan **78,95%** informasi, sehingga masih berguna untuk visualisasi, tetapi belum mencapai batas 80%.

#### Interpretasi Loading

- **PC1** paling dominan dipengaruhi Harga (0,5018), RAM (0,4941), Storage (0,4566), dan Kamera (0,4428). Komponen ini terutama menggambarkan kombinasi spesifikasi dan kelas harga smartphone.
- **PC2** paling dominan dipengaruhi Berat (0,5895), Baterai (0,5321), dan Layar (0,4763). Komponen ini menggambarkan kombinasi karakteristik fisik dan kapasitas perangkat.

#### Hasil K-Means Smartphone

Jumlah cluster terpilih adalah **K = 4**, dengan silhouette score **0,7101** pada ruang PCA.

| Cluster | Harga (juta Rp) | RAM (GB) | Storage (GB) | Kamera (MP) | Baterai (mAh) | Berat (g) | Layar (inci) | Jumlah |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 5,06 | 8,38 | 228,00 | 85,12 | 4657,81 | 178,09 | 6,45 | 32 |
| 1 | 7,92 | 14,13 | 384,00 | 56,53 | 6228,33 | 233,97 | 6,79 | 30 |
| 2 | 14,71 | 14,43 | 374,86 | 130,36 | 4521,43 | 203,36 | 6,46 | 28 |
| 3 | 1,56 | 3,23 | 45,87 | 10,50 | 5621,67 | 199,80 | 6,69 | 30 |

Secara umum, Cluster 0 dan 3 diberi nama **Entry-level**, sedangkan Cluster 1 dan 2 diberi nama **Premium / flagship**. Penamaan didasarkan pada kombinasi rata-rata harga, RAM, storage, kamera, baterai, berat, dan layar.

Perbandingan hasil clustering PCA dengan clustering pada tujuh fitur asli menunjukkan **2 dari 120 smartphone** berbeda kelompok setelah label cluster diselaraskan. Hal ini menunjukkan bahwa reduksi PCA dua dimensi mempertahankan sebagian besar pola cluster, tetapi tetap menghilangkan sebagian informasi.

#### Prediksi Smartphone Baru

| Smartphone | Harga | RAM | Storage | Cluster | Segmen |
|---|---:|---:|---:|---:|---|
| H1 | 1,7 | 3 | 64 | 3 | Entry-level |
| H2 | 14 | 12 | 512 | 2 | Premium / flagship |
| H3 | 9 | 16 | 256 | 1 | Premium / flagship |
| H4 | 5 | 8 | 256 | 0 | Entry-level |

Data smartphone baru diproses dengan urutan **scaling → PCA → K-Means** menggunakan objek yang telah dilatih pada data training. Tanpa scaling, proyeksi PCA dapat menjadi tidak konsisten karena perbedaan skala antarfitur.

---

### C. Q-Learning – Maze / Labirin

Environment menggunakan peta berukuran **7 × 9** dengan komposisi:
- Sel kosong (`.`): 39
- Tembok (`W`): 17
- Lubang (`H`): 4
- Start (`S`): 1
- Lumpur (`M`): 1
- Goal (`G`): 1

Reward yang digunakan:
- Sel kosong dan start: -1
- Lumpur: -10
- Tembok: -1
- Lubang: -20 dan episode berakhir
- Goal: +20 dan episode berakhir

#### Perbandingan Jalur Manual

| Jalur | Langkah | Total Reward |
|---|---:|---:|
| Melewati lumpur | 8 | 4 |
| Tidak melewati lumpur | 10 | 11 |

Jalur tanpa lumpur lebih baik karena memberikan total reward **11**, lebih tinggi daripada jalur melalui lumpur yang memperoleh reward **4**.

#### Random Agent

Pengujian dilakukan sebanyak 1.000 episode dengan maksimal 100 langkah.

| Akhir Episode | Jumlah Episode | Rata-rata Langkah | Rata-rata Reward |
|---|---:|---:|---:|
| Goal | 61 | 46,15 | -52,74 |
| Hole | 919 | 28,52 | -56,22 |
| Time out | 20 | 100,00 | -129,70 |

Rata-rata seluruh episode adalah **31,02 langkah** dan total reward rata-rata **-57,48**. Random agent sering gagal karena memilih aksi secara acak tanpa mempelajari jalur.

#### Training Q-Learning

Hyperparameter utama: alpha = 0,1; gamma = 0,9; epsilon awal = 1,0; epsilon decay = 0,99; epsilon minimum = 0,05; 500 episode; maksimal 100 langkah.

- Rata-rata reward 50 episode pertama: **-44,36**.
- Rata-rata reward 50 episode terakhir: **10,22**.
- Pada episode 251–300, agent mencapai goal pada **50 dari 50 episode**.
- Hasil policy dari start mencapai goal dalam **10 langkah** dengan total reward **11**, tanpa melewati lumpur.

Aksi terbaik pada state start adalah `down` dengan Q-value **1,6226**. Pada sel tepat di atas lumpur, aksi terbaik adalah `right` dengan Q-value **5,9432**.

#### Eksperimen Reward Lumpur

| Reward Lumpur | Reward Jalur Lumpur | Reward Jalur Tanpa Lumpur | Hasil Policy |
|---:|---:|---:|---|
| -1 | 13 | 11 | Melewati lumpur |
| -2 | 12 | 11 | Melewati lumpur |
| -5 | 9 | 11 | Tidak melewati lumpur |
| -10 | 4 | 11 | Tidak melewati lumpur |

Kedua jalur memiliki reward sama ketika reward lumpur bernilai **-3**. Pada nilai tersebut, jalur yang dipilih dapat berbeda untuk random state yang berbeda karena proses eksplorasi dan pembelajaran Q-value.

#### Eksperimen Hyperparameter

- Alpha 0,01 menghasilkan policy yang belum berhasil mencapai goal dalam pengujian akhir (time out, reward -100).
- Alpha 0,1 dan 0,5 menghasilkan policy yang mencapai goal dengan reward 11.
- Epsilon decay 0,9; 0,99; dan 0,999 menghasilkan policy akhir yang mencapai goal dengan reward 11 pada eksperimen ini.

Alpha mengatur besar pembaruan Q-value. Alpha terlalu kecil dapat memperlambat pembelajaran. Epsilon decay mengatur kecepatan eksplorasi berkurang; decay yang sangat lambat membuat agent lebih sering mencoba aksi acak selama training.

---

### D. Pemahaman Konsep

1. **Supervised, Unsupervised, dan Reinforcement Learning**  
   Supervised learning menggunakan data berlabel, contohnya klasifikasi email spam. Unsupervised learning menggunakan data tanpa label untuk menemukan pola, contohnya segmentasi pelanggan. Reinforcement learning belajar melalui interaksi dengan lingkungan dan reward, contohnya robot yang belajar mencari jalan di labirin.

2. **Inertia dan Silhouette Score**  
   Inertia cenderung turun saat jumlah cluster bertambah karena data dapat ditempatkan lebih dekat ke centroid. Karena itu, inertia terkecil saja tidak cukup untuk menentukan K. Elbow mencari titik ketika penurunan inertia mulai melandai, sedangkan silhouette menilai kekompakan cluster sekaligus jarak terhadap cluster lain.

3. **Informasi yang Hilang pada PCA**  
   PCA menggabungkan tujuh fitur menjadi dua komponen sehingga sebagian variasi dan detail fitur asli tidak lagi terlihat. PC1 dan PC2 merupakan kombinasi matematis, bukan fitur nyata seperti harga atau RAM. Interpretasi cluster tetap perlu menggunakan fitur asli agar karakteristik segmen mudah dipahami.

4. **Exploration dan Exploitation**  
   Exploration berarti mencoba aksi baru, sedangkan exploitation memilih aksi yang saat ini diperkirakan paling menguntungkan. Jika epsilon selalu 1, agent terus bertindak acak. Jika epsilon selalu 0 sejak awal, agent dapat memilih aksi buruk karena Q-value belum terlatih. Penurunan epsilon bertahap menyeimbangkan keduanya.

5. **Desain Reward**  
   Jika setiap langkah biasa diberi reward +1, agent dapat terdorong memperpanjang perjalanan karena setiap langkah memberikan keuntungan. Perilaku ini belum tentu sesuai dengan tujuan mencari jalur tercepat. Reward harus dirancang agar mendorong perilaku yang benar dalam jangka panjang.

---

### Bonus – Perbandingan dengan scikit-learn

- K-Means pelanggan kopi menghasilkan inertia **23,691** pada implementasi sendiri dan scikit-learn; silhouette keduanya **0,6325**.
- Explained variance PCA pada implementasi sendiri dan scikit-learn sesuai untuk komponen yang dibandingkan.
- Pada PCA + K-Means, inertia implementasi sendiri **57,9624**, sedangkan scikit-learn **57,9853**.
- Silhouette PCA implementasi sendiri **0,7101**, sedangkan scikit-learn **0,7091**.
- Loading PCA yang dibandingkan memiliki nilai yang sama pada hasil eksperimen ini.

Perbedaan kecil dapat disebabkan oleh strategi inisialisasi centroid, jumlah inisialisasi, aturan konvergensi, dan penanganan cluster kosong. Tanda loading PCA dapat terbalik tanpa mengubah makna komponen. Nomor label cluster juga bersifat arbitrer sehingga perbandingan dilakukan melalui pola keanggotaan, bukan hanya nomor label.

---

## File Repositori

Struktur repositori yang disarankan:

```text
uas-machine-learning-241011400456/
├── README.md
├── tugas_UAS_Rivaldo_Ferdiansyah_Jawaban_Saja.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

Notebook berisi kode implementasi, tabel hasil, grafik, dan analisis. Dataset disertakan agar notebook dapat dijalankan kembali.
