# Research Gap

## Topik
Perbandingan foundation model **Prithvi-EO-2.0** dengan **U-Net ResNet-50** untuk klasifikasi
tutupan hutan (Hutan / Non-hutan) dari citra Sentinel-2 di TN Bromo Tengger Semeru (TNBTS) + buffer
dengan skenario data latih terbatas.

## Penelitian Terkait

| No | Penulis (Tahun) | Publikasi | Metode | Data & Lokasi | Hasil Utama | Kekurangan / Celah |
|---|---|---|---|---|---|---|
| 1 | Wiratama et al. (2025) | ISPRS Archives XLVIII-G-2025 (prosiding) | Prithvi-EO-1.0 (100M), Clay, U-Net++ (SE-ResNeXt) | 140 tile Sentinel-2 (2023–2024), Sumatra & Kalimantan, 12 kelas | mIoU: Clay 0,4819; U-Net++ 0,4073; Prithvi 0,3678. IoU kelas Forest: U-Net++ 0,6502; Prithvi 0,6317 | Masih Prithvi versi 1.0 dengan backbone dibekukan; citra dipilih visual dan label manual; dataran rendah; tanpa skenario data terbatas. Penulis menyarankan uji Prithvi 2.0 dan wilayah lain |
| 2 | Szwarcman et al. (2024) | arXiv:2412.02732 (preprint) | Prithvi-EO-2.0 (300M/600M), ViT + embedding waktu dan lokasi | 4,2 juta sampel HLS 30 m, global | Mengungguli Prithvi-EO-1.0 sekitar 8% di GEO-Bench; butuh lebih sedikit data berlabel | Belum diuji khusus pada hutan pegunungan tropis Indonesia |
| 3 | Kalinaki & Malik (2023) | Int. J. Applied Earth Observation and Geoinformation | FCD-AttResU-Net (U-Net + attention + residual) | Sentinel-2, hutan tropis | Mengungguli U-Net standar, Attention U-Net, DeepLabv3+, Deep Res-U-Net | Hanya keluarga CNN, tanpa pembanding foundation model |
| 4 | Vo Quang et al. (2025) | Frontiers in Remote Sensing 6:1538808 | Random Forest, U-Net, SegNet, ResNet-UNet | Time series Sentinel-2, hutan terdegradasi Guinea | U-Net paling robust, dipakai menggantikan interpretasi visual | Lokasi Afrika; tanpa foundation model |
| 5 | Venter et al. (2022) | Remote Sensing 14(16):4101 | Perbandingan peta global Dynamic World, WorldCover, Esri | Global, 10 m | Akurasi keseluruhan Esri 75%, DW 72%, WC 65%; kelas pohon/tree akurasi 81%; Esri dan DW sesuai baik untuk kelas pohon | Akurasi lokal bervariasi, sehingga label global perlu disaring (dasar test set Esri–DW) |
| 6 | Brown et al. (2022) | Scientific Data 9:251 | Dynamic World, deep learning near real-time | Sentinel-2, global, 10 m | Peta LULC 9 kelas tersedia di GEE | Peta global, bukan model khusus lokasi |

## Celah Penelitian
1. **Versi model**: penelitian di Indonesia (Wiratama et al., 2025) masih memakai Prithvi-EO-1.0 dan
   menyarankan evaluasi Prithvi-EO-2.0.
2. **Lokasi**: studi sebelumnya berada di dataran rendah Sumatra–Kalimantan; hutan pegunungan
   (TNBTS) dengan topografi curam dan tutupan awan tinggi belum diuji.
3. **Data latih terbatas**: belum ada perbandingan kestabilan foundation model vs CNN saat data
   latih dikurangi (10%, 25%, 50%, 100%) untuk pemetaan hutan Indonesia.
4. **Label objektif**: studi sebelumnya memakai pemilihan citra visual dan label manual; pemakaian
   label peta global (Esri) dengan test set dari kesepakatan Esri–Dynamic World masih jarang.

## Kontribusi Penelitian
- Evaluasi Prithvi-EO-2.0 vs U-Net ResNet-50 untuk klasifikasi Hutan / Non-hutan di TNBTS
- Analisis kinerja pada skenario data latih terbatas
- Alur pelabelan otomatis dan objektif berbasis peta global (Esri + Dynamic World) di Google Earth Engine
- Peta tutupan hutan TNBTS (QGIS) dan visualisasi web (Flask)

## Referensi Data
- Karra, K. et al. (2021). Global land use/land cover with Sentinel-2 and deep learning. IGARSS 2021. (Esri 10m LULC)
