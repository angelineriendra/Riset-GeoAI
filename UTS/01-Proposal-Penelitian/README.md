# 01 — Proposal Penelitian

## Judul
**Klasifikasi Tutupan Hutan Lanskap Bromo Tengger Semeru pada Citra Sentinel-2 Menggunakan *Geospatial Foundation Model* Prithvi-EO-2.0**

Peminatan: Komputasi Visual

## Latar Belakang
Deforestasi di Indonesia terus terjadi, termasuk perambahan di kawasan Taman Nasional Bromo Tengger Semeru (TNBTS). Pemantauan nasional masih berskala kasar (1:250.000), sehingga diperlukan pemetaan per piksel yang lebih rinci. *Geospatial Foundation Model* (GFM) seperti Prithvi-EO-2.0 telah dilatih awal pada jutaan citra satelit, tetapi keunggulannya dibanding model segmentasi biasa belum konsisten dan belum banyak diuji di Indonesia.

## Rumusan Masalah
1. Bagaimana kinerja Prithvi-EO-2.0 dibandingkan U-Net ResNet-50 dan SegFormer dalam segmentasi tutupan hutan per piksel pada citra Sentinel-2 di lanskap TNBTS dengan protokol yang setara?
2. Bagaimana pengaruh jumlah data latih (10% dan 100%) terhadap kinerja ketiga model?

## Tujuan
1. Mengukur dan membandingkan kinerja ketiga model dengan protokol yang setara.
2. Mengukur perubahan kinerja ketiga model saat data latih dikurangi menjadi 10%.

## Batasan
- Wilayah: TNBTS + penyangga 3 km, tahun 2025
- Kelas: Hutan dan Non-hutan
- Label dari peta global (Esri + Dynamic World), bukan survei lapangan
- Input: satu komposit tahunan Sentinel-2, 6 band
- *Website* hanya untuk visualisasi hasil

## Metode Singkat
| Tahap | Rencana |
|---|---|
| Data | Komposit median Sentinel-2 2025, label konsensus Esri + Dynamic World |
| Pembagian | Blok 5 × 5 km: 70% latih, 15% validasi, 15% uji |
| Model | Prithvi-EO-2.0 + UperNet (utama), U-Net ResNet-50, SegFormer-B2 |
| Eksperimen | E1: perbandingan 3 model; E2: data latih 10% vs 100%; 5 *seed* |
| Evaluasi | mIoU (utama), IoU, Precision, Recall, F1, validasi Hansen |
| Luaran | Peta tutupan hutan di QGIS dan *website* (Flask + Leaflet) |

## Manfaat
- **Akademis:** memberi bukti apakah GFM layak dipakai untuk pemetaan hutan di Indonesia dibanding model segmentasi biasa.
- **Praktis:** peta tutupan hutan 10 m yang dapat melengkapi pemantauan kawasan konservasi.
