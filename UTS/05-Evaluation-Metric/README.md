# Rencana Evaluation Metric

Evaluasi perbandingan **Prithvi-EO-2.0** (model utama) dan **U-Net ResNet-50** (pembanding)
untuk klasifikasi 2 kelas: **Hutan / Non-hutan** di TNBTS + buffer.

Data uji: piksel yang labelnya sama antara Esri dan Dynamic World (test set bersih).

## 1. Metrik Akurasi

| Metrik | Rumus | Kegunaan |
|---|---|---|
| Overall Accuracy (OA) | (TP + TN) / (TP + TN + FP + FN) | Persentase piksel yang benar secara keseluruhan |
| Precision (Hutan) | TP / (TP + FP) | Dari piksel yang diprediksi hutan, berapa yang benar hutan |
| Recall (Hutan) | TP / (TP + FN) | Dari piksel hutan sebenarnya, berapa yang terdeteksi |
| F1-score (Hutan) | 2 × P × R / (P + R) | Keseimbangan precision dan recall |
| IoU (per kelas) | TP / (TP + FP + FN) | Overlap prediksi dengan label; **metrik utama** |
| mIoU | rata-rata IoU Hutan dan Non-hutan | Kinerja keseluruhan, adil untuk kelas tidak seimbang |
| Cohen's Kappa | (Po − Pe) / (1 − Pe) | Kesepakatan di luar kebetulan; pelengkap |

Keterangan: TP = hutan diprediksi hutan, TN = non-hutan diprediksi non-hutan,
FP = non-hutan diprediksi hutan, FN = hutan diprediksi non-hutan.

## 2. Confusion Matrix 2×2

|  | Prediksi Hutan | Prediksi Non-hutan |
|---|---|---|
| **Aktual Hutan** | TP | FN |
| **Aktual Non-hutan** | FP | TN |

## 3. Skenario Data Latih Terbatas

Kedua model dilatih dengan **10%, 25%, 50%, dan 100%** data latih, lalu diuji pada test set yang sama.
Hasilnya digambar sebagai grafik **mIoU vs persentase data latih** untuk melihat model mana yang
lebih stabil saat data sedikit.

## 4. Efisiensi Komputasi

| Aspek | Keterangan |
|---|---|
| Jumlah parameter (total & trainable) | Ukuran model |
| Waktu pelatihan per epoch | Biaya pelatihan |
| Waktu inferensi per patch | Kecepatan pemetaan |

## 5. Metrik Utama Penentu
- **Utama**: IoU kelas Hutan dan mIoU
- **Pendukung**: F1-score Hutan, OA, Kappa
- **Visual**: peta hasil klasifikasi di QGIS dibandingkan dengan label

## Referensi
- Wiratama et al. (2025) memakai IoU/mIoU untuk membandingkan foundation model dan U-Net++ pada Sentinel-2 Indonesia.
