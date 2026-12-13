# 03 — Research Gap

## 1. Latar masalah
- Deforestasi Indonesia tahun 2025 mencapai 433.751 ha, naik 66% dari tahun sebelumnya (Auriga Nusantara, 2026).
- Di TNBTS, kehilangan tutupan pohon juga terjadi, termasuk kasus perambahan di Blok Gunung Kundi (Gakkum KLHK, 2024).
- Pemantauan resmi nasional (SIMONTANA, KLHK) bekerja pada skala 1:250.000, sehingga perubahan kecil di tingkat lanskap sulit terlihat. Pemetaan per piksel 10 m dari Sentinel-2 berpotensi melengkapinya.
- *Geospatial Foundation Model* (GFM) seperti Prithvi-EO-2.0 sudah dilatih awal pada jutaan citra satelit, tetapi apakah GFM benar-benar lebih baik daripada model segmentasi biasa masih belum konsisten di berbagai penelitian.

## 2. Penelitian terdahulu

| Penelitian | Temuan utama | Dasar untuk penelitian ini |
|---|---|---|
| Wiratama dkk. (2025) | Pada klasifikasi tutupan lahan Sentinel-2 di Sumatra dan Kalimantan, Prithvi-EO-1.0 (*encoder* dibekukan) mendapat mIoU 0,37, kalah dari U-Net++ (0,41); Clay terbaik (0,48) | Celah: hasil Prithvi di Indonesia masih rendah dan belum memakai versi 2.0 dengan *fine-tuning* penuh |
| Szwarcman dkk. (2024) | Prithvi-EO-2.0 unggul sekitar 8% dari versi 1.0 pada benchmark GEO-Bench | Alasan memilih Prithvi-EO-2.0 |
| Jakubik dkk. (2023) | Prithvi tetap akurat walau label latih dikurangi sekitar 90% (IoU > 80% pada pemetaan banjir); selisih dengan U-Net kecil di wilayah yang sama | Dasar eksperimen data latih 10% vs 100% |
| Corley dkk. (2026) | Model yang sama pada dataset yang sama bisa dilaporkan berbeda hingga 32 poin mIoU antarpaper karena protokol pelatihan tidak setara | Dasar protokol setara: semua model dilatih dengan pengaturan dan anggaran *tuning* yang sama |
| Simumba dkk. (2025) — GEO-Bench-2 | Membekukan *encoder* menurunkan kinerja dan mengubah peringkat model | Alasan memakai *fine-tuning* penuh |
| Herlawati & Handayanto (2024) | U-Net dan DeepLabV3+ dipakai untuk segmentasi tutupan lahan di Indonesia | Dasar U-Net sebagai pembanding CNN |

## 3. Celah penelitian
1. **Wilayah dan tugas:** evaluasi Prithvi di Indonesia masih sedikit, dan yang ada memakai Prithvi-EO-1.0 dengan *encoder* dibekukan pada banyak kelas tutupan lahan. Belum ada evaluasi Prithvi-EO-2.0 untuk **segmentasi tutupan hutan per piksel**.
2. **Keadilan perbandingan:** banyak penelitian GFM membandingkan model dengan pengaturan pelatihan yang berbeda, sehingga hasilnya sulit dipercaya.
3. **Jumlah data:** keunggulan GFM yang paling sering diklaim adalah tetap baik dengan sedikit data latih, tetapi klaim ini belum diuji untuk hutan tropis pegunungan di Indonesia.

## 4. Novelty yang direncanakan
Membandingkan Prithvi-EO-2.0 dengan model segmentasi CNN (U-Net ResNet-50) dan *transformer* (SegFormer) untuk segmentasi tutupan hutan per piksel di lanskap TNBTS, dengan **protokol setara** dan **jumlah data latih berbeda** (10% dan 100%).

## 5. Batas klaim
- Tidak mengklaim perbandingan *encoder* dibekukan vs *fine-tuning* sebagai hal baru (sudah dilakukan Jakubik dkk., 2023 dan GEO-Bench-2).
- Jika Prithvi unggul atas SegFormer, kesimpulannya "lebih baik dari *transformer* segmentasi umum", bukan semata karena *pretraining* satelit, sebab arsitektur dan ukuran modelnya juga berbeda.

## Referensi
- Auriga Nusantara. (2026). *Status Deforestasi Indonesia 2025*. https://auriga.or.id/press_release/detail/65/status-deforestasi-indonesia-2025
- Corley, I., dkk. (2026). No one knows the state of the art in geospatial foundation models. arXiv. https://arxiv.org/abs/2605.12678
- Gakkum KLHK. (2024). Siaran pers perambahan kawasan Taman Nasional Bromo Tengger Semeru.
- Herlawati, & Handayanto, R. T. (2024). Land cover segmentation of multispectral images using U-Net and DeeplabV3+ architecture. *Jurnal Ilmu Komputer dan Informasi*, 17(1), 89–96.
- Jakubik, J., dkk. (2023). Foundation models for generalist geospatial artificial intelligence. arXiv. https://arxiv.org/abs/2310.18660
- Simumba, N., dkk. (2025). GEO-Bench-2: From performance to capability, rethinking evaluation in geospatial AI. arXiv. https://arxiv.org/abs/2511.15658
- Szwarcman, D., dkk. (2024). Prithvi-EO-2.0: A versatile multi-temporal foundation model for Earth observation applications. arXiv. https://arxiv.org/abs/2412.02732
- Wiratama, W., dkk. (2025). Comparative analysis of fine-tuned foundation models for land cover classification using Sentinel-2 imagery, study area: Sumatra and Kalimantan, Indonesia. *ISPRS Archives*, XLVIII-G-2025, 1559–1564.
