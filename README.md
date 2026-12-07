# Analisis Kinerja Distribusi Regional

Proyek ini mengolah DataCo Smart Supply Chain untuk membentuk KPI regional dan membandingkan **K-Medoids (PAM)**, **K-Means**, dan **Fuzzy C-Means (FCM)** pada 23 region. Lima fitur yang dipakai adalah Late Delivery Rate (LDR), Average Actual Shipping Days (AASD), Order Volume (OV), Average Sales per Order (ASO), dan Average Profit per Order (APO). Order Volume ditransformasi `log10`, lalu semua fitur dinormalisasi Min-Max sebelum clustering.

## Struktur repositori

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                  # dataset mentah lokal, diabaikan Git
│   └── processed/            # KPI dan konteks region hasil notebook 01
├── notebooks/
│   ├── 01_preprocessing_kpi.ipynb
│   ├── 02_kmedoids_pam.ipynb
│   └── 03_kmeans_fcm_comparison.ipynb
└── results/
    ├── pam/
    ├── kmeans_fcm/
    └── figures/
```

## Dataset

Dataset mentah tidak disertakan karena ukuran filenya besar. Unduh dari https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis?resource=download lalu simpan dengan nama persis `DataCoSupplyChainDataset.csv` di `data/raw/`. Notebook 01 membaca kolom dan data dari file tersebut. File CSV mentah di `data/raw/` diabaikan Git; `.gitkeep` menjaga folder tetap ada.

## Menjalankan

Gunakan Python 3.10 atau lebih baru. Dari root repositori:

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Jalankan notebook sesuai urutan **01 → 02 → 03**. Notebook 01 membutuhkan dataset mentah. Notebook 02 dan 03 dapat dijalankan langsung dari file KPI terproses yang sudah disertakan.

## Ringkasan perbandingan

| Metode | k efektif | Silhouette (lebih besar lebih baik) | Davies-Bouldin (lebih kecil lebih baik) | Ukuran klaster |
|---|---:|---:|---:|---|
| K-Medoids (PAM) | 4 | 0.253190 | 0.971249 | [12, 8, 2, 1] |
| K-Means | 4 | 0.245483 | 0.964814 | [11, 9, 2, 1] |
| Fuzzy C-Means | 4 | 0.182400 | 1.446664 | [9, 7, 4, 3] |

Angka baseline dibaca dari `results/kmeans_fcm/perbandingan_3_metode.csv`. PAM memperoleh Silhouette tertinggi pada baseline ini.

## Visualisasi

### PCA tiga metode

![PCA tiga metode](results/figures/fig_pca_3_metode.png)

### Perbandingan metrik

![Perbandingan metrik](results/figures/fig_perbandingan_metrik.png)

### Silhouette per region

![Silhouette per region](results/figures/fig_silhouette_region_3_metode.png)
