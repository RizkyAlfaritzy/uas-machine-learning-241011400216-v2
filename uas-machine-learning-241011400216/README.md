# Tugas UAS Machine Learning

- **Nama:** Rizky Al’Farizy
- **NIM:** 241011400216
- **Kelas:** Reg B 
- **Random State:** `16` (2 digit terakhir NIM)

## Struktur Repositori

```text
uas-machine-learning-241011400216/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Ringkasan Hasil Pengerjaan

### 1. Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **K Terpilih:** `K = 4` (konsisten antara *Elbow Method* dengan inertia `23.6910` dan puncak *Silhouette Score* sebesar `0.6325`).
- **Profil 4 Segmen Pelanggan:**
  - **Cluster 0 – Pelanggan Reguler Menengah (31 pelanggan):** rata-rata `13.87` kunjungan/bulan, belanja `Rp 75.81 ribu`.
  - **Cluster 1 – Pelanggan Sultan / Premium (24 pelanggan):** rata-rata `10.33` kunjungan/bulan, belanja `Rp 121.79 ribu`.
  - **Cluster 2 – Pelanggan Harian Hemat (35 pelanggan):** rata-rata `21.80` kunjungan/bulan, belanja `Rp 27.91 ribu`.
  - **Cluster 3 – Pelanggan Sesekali Ekonomis (30 pelanggan):** rata-rata `4.47` kunjungan/bulan, belanja `Rp 47.37 ribu`.
- **Prediksi Pelanggan Baru:** `P1 → C2`, `P2 → C3`, `P3 → C1`, `P4 → C0`, `P5 → C1` (pelanggan `P5` paling meragukan karena jarak ke C1 `0.8330` hampir sama dengan ke C0 `1.0019`, selisih `0.1689`).

### 2. Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance PCA:** `PC1 = 44.52%` (sumbu harga & performa inti: Harga, RAM, Storage, Kamera) dan `PC2 = 34.43%` (sumbu fisik & daya: Berat, Baterai, Layar), total kumulatif 2 komponen = **`78.95%`** (3 komponen = `85.81%`).
- **K Terpilih pada Ruang PCA:** `K = 4` (inertia `57.9853`, *Silhouette Score* `0.7091`). Perbandingan dengan K-Means 7 fitur asli menghasilkan kecocokan **117 dari 120 smartphone (97.50%)**.
- **Profil 4 Segmen Smartphone:**
  - **Cluster 0 – Flagship Kamera & Performa (27 unit):** harga rata-rata `Rp 14.81 jt`, RAM `14.52 GB`, kamera `133.33 MP`.
  - **Cluster 1 – Mid-Range Ringkas (33 unit):** harga `Rp 5.27 jt`, kamera `84.06 MP`, berat paling ringan `179.03 g`.
  - **Cluster 2 – Gaming / Baterai Jumbo (30 unit):** harga `Rp 7.92 jt`, RAM `14.13 GB`, baterai `6228.33 mAh`, berat `233.97 g`.
  - **Cluster 3 – Entry-Level Ekonomis (30 unit):** harga `Rp 1.56 jt`, RAM `3.23 GB`, storage `45.87 GB`.
- **Prediksi Smartphone Baru:** `H1 → C3`, `H2 → C0`, `H3 → C2`, `H4 → C1`.

### 3. Bagian C – Q-Learning (`Maze_Map.csv`)
- **Performa Pembelajaran (`mud_reward = -10`):** Rata-rata reward meningkat dari `-46.24` (50 episode pertama) menjadi `+9.96` (50 episode terakhir), dan agent mulai konsisten mencapai `G` (≥94% per blok 50 episode) sejak episode ke-201.
- **Jalur Optimal yang Dipelajari:** Memutar menghindari lumpur `(3, 1)` melalui rute `(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)` dalam **10 langkah** dengan **total reward `+11`**.
- **Eksperimen Reward Lumpur:** Agent melewati lumpur (8 langkah) pada `mud_reward = -1` (reward `+13`) dan `-2` (reward `+12`), serta memutar (10 langkah, reward `+11`) pada `mud_reward = -5` dan `-10`. Nilai impas kedua jalur berada pada `mud_reward = -3`.
