# 02 — Dataset Riset

## Wilayah
| Item | Nilai |
|---|---|
| Wilayah | TNBTS + penyangga 3 km, daratan |
| Luas | 9.998.515 piksel (±99.985 ha) |
| Proyeksi | EPSG:32749 (UTM 49S), 10 m |

## Citra Sentinel-2
| Item | Nilai |
|---|---|
| Koleksi | Sentinel-2 L2A *harmonized* (Google Earth Engine) |
| Periode | 1 Januari – 31 Desember 2025 |
| Jumlah scene | 363 (49MFM 92, 49MGM 91, 49LFL 90, 49LGL 90) |
| Masker awan | Cloud Score+, cs_cdf ≥ 0,6 |
| Komposit | Median tahunan |
| Band | B2, B3, B4, B8A, B11, B12 |

## Label
| Kelas | Aturan | Piksel | Persen |
|---|---|---|---|
| Hutan | Esri = Trees dan p(pohon) Dynamic World ≥ 0,6 | 5.768.146 | 76,8% |
| Non-hutan | Esri = non-pohon dan p(pohon) Dynamic World ≤ 0,4 | 1.739.829 | 23,2% |
| Diabaikan | Kedua peta tidak sepakat | 2.490.540 | — |

**Pemilihan 2 kelas:** skema 6 dan 3 kelas diuji dengan kesepakatan Esri, Dynamic World, dan ESA WorldCover. Semak/sabana (0,38) dan pertanian (0,40) gagal ambang konsensus 0,5; Hutan (0,89) dan Non-hutan (0,60) lolos.

## Pembagian Data
| Bagian | Blok 5 km | Piksel Hutan | Piksel Non-hutan |
|---|---|---|---|
| Latih | 34 | 4.035.095 | 959.403 |
| Validasi | 8 | 894.986 | 298.741 |
| Uji | 8 | 808.625 | 420.656 |

- *Patch* 224 × 224 piksel; 320 patch latih (langkah 112 piksel)
- Eksperimen data sedikit: 10% patch latih (diambil bertingkat)
- Bobot kelas: Hutan 0,62; Non-hutan 2,60

## Data Pendukung
| Data | Kegunaan |
|---|---|
| Hansen GFC v1.12 | Validasi independen dan urgensi kehilangan hutan |
| Jenis non-hutan (konsensus ≥ 2 dari 3 peta) | Analisis kesalahan per jenis, tidak untuk pelatihan |
| WDPA | Batas TNBTS |

## File
| File | Isi |
|---|---|
| `tnbts3km_2025_8band.tif` | 6 band + label + Hansen |
| `tnbts3km_2025_jenis_nonhutan.tif` | Jenis non-hutan untuk evaluasi |
| `batas_wilayah_tnbts3km_2025.shp` | Batas wilayah untuk QGIS |

Data diekspor dengan script GEE `skripsiv2_05_ekspor_data.js` dan `skripsiv2_08_ekspor_jenis_nonhutan.js`.
