# 05 — Metrik Evaluasi

## 1. Prinsip evaluasi
- Evaluasi hanya dilakukan pada **blok uji** (15% wilayah) yang tidak pernah dipakai saat pelatihan maupun pemilihan *hyperparameter*.
- Piksel yang labelnya diabaikan (peta tidak sepakat) **tidak dihitung**.
- Pemilihan *hyperparameter* dan *early stopping* memakai **blok validasi**, bukan blok uji.
- Setiap konfigurasi dilatih ulang dengan **5 *seed*** berbeda; hasil dilaporkan sebagai **rata-rata ± simpangan baku**.

## 2. Confusion matrix
Dasar semua metrik, untuk 2 kelas:

|  | Prediksi Hutan | Prediksi Non-hutan |
|---|---|---|
| **Label Hutan** | TP (Hutan) | FN (Hutan) |
| **Label Non-hutan** | FP (Hutan) | TN (Hutan) |

## 3. Metrik utama: mIoU
Intersection over Union per kelas *c*:

$$IoU_c = \frac{TP_c}{TP_c + FP_c + FN_c}$$

Mean IoU:

$$mIoU = \frac{1}{K}\sum_{c=1}^{K} IoU_c \quad (K = 2)$$

**Alasan memilih mIoU:** metrik standar segmentasi semantik dan dipakai pada benchmark GFM (GEO-Bench, PANGAEA) serta penelitian terdahulu (Wiratama dkk., 2025), sehingga hasil dapat dibandingkan. mIoU memberi bobot sama pada kedua kelas, sehingga tidak tertutupi oleh kelas mayoritas (hutan).

## 4. Metrik pendukung
| Metrik | Rumus | Fungsi |
|---|---|---|
| Precision | $\frac{TP}{TP + FP}$ | Seberapa tepat prediksi suatu kelas |
| Recall | $\frac{TP}{TP + FN}$ | Seberapa banyak piksel suatu kelas yang tertangkap |
| F1-score | $\frac{2 \cdot P \cdot R}{P + R}$ | Keseimbangan precision dan recall |
| Overall Accuracy (OA) | $\frac{\sum TP}{N}$ | Pelengkap saja; bisa menyesatkan karena kelas tidak seimbang |

Precision, recall, dan F1 dihitung **per kelas** (Hutan dan Non-hutan).

## 5. Analisis tambahan
| Analisis | Isi | Tujuan |
|---|---|---|
| Kesalahan per jenis non-hutan | Persentase piksel non-hutan yang diprediksi hutan, dipisah per jenis (semak/sabana, pertanian, permukiman, lahan terbuka, air) | Mengetahui jenis non-hutan yang paling sering tertukar dengan hutan |
| Validasi Hansen | Kesesuaian prediksi hutan dengan peta hutan Hansen Global Forest Change (dua arah) | Pembanding independen, karena label Esri dan Dynamic World sama-sama dari Sentinel-2 |
| Efisiensi komputasi | Jumlah parameter, waktu latih per *epoch*, waktu inferensi per *patch*, memori GPU | Mempertimbangkan biaya, bukan hanya akurasi |
| Pengaruh jumlah data | Selisih mIoU antara data latih 10% dan 100% | Menjawab rumusan masalah 2 |

## 6. Aturan menarik kesimpulan
- Satu model dinyatakan lebih unggul hanya jika selisih rata-rata mIoU **lebih besar dari simpangan baku antar-*seed***.
- Selisih yang lebih kecil dilaporkan sebagai **tidak berbeda nyata**, bukan sebagai keunggulan.

## Referensi
- Farhadpour, S., Warner, T. A., & Maxwell, A. E. (2024). Selecting and interpreting multiclass loss and accuracy assessment metrics for classifications with class imbalance. *Remote Sensing*, 16, 533.
- Hansen, M. C., dkk. (2013). High-resolution global maps of 21st-century forest cover change. *Science*, 342(6160), 850–853.
- Lacoste, A., dkk. (2023). GEO-Bench: Toward foundation models for Earth monitoring. *NeurIPS Datasets and Benchmarks*.
- Marsocci, V., dkk. (2024). PANGAEA: A global and inclusive benchmark for geospatial foundation models. arXiv.
- Wiratama, W., dkk. (2025). Comparative analysis of fine-tuned foundation models for land cover classification using Sentinel-2 imagery. *ISPRS Archives*, XLVIII-G-2025, 1559–1564.
