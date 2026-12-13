# 02 — Rencana Dataset

## 1. Wilayah studi
| Item | Rencana |
|---|---|
| Wilayah | Lanskap Taman Nasional Bromo Tengger Semeru (TNBTS) + daerah penyangga 3 km, daratan saja |
| Batas | Poligon TNBTS dari WDPA, di-*buffer* 3 km |
| Sistem koordinat | UTM zona 49S (EPSG:32749), resolusi 10 m |
| Alasan penyangga | Kawasan konservasi didominasi hutan; penyangga menambah contoh non-hutan (pertanian, permukiman) sekaligus mencakup area yang paling rawan perambahan |

## 2. Sumber data yang akan dipakai
Semua data terbuka dan diolah di Google Earth Engine (GEE).

| Data | Rencana kegunaan |
|---|---|
| Sentinel-2 L2A *harmonized* tahun 2025 | Citra input model |
| Cloud Score+ | Menyaring piksel berawan |
| Esri 10m Land Cover 2025 | Sumber label (bersama Dynamic World) |
| Dynamic World 2025 | Sumber label (probabilitas tutupan pohon) |
| ESA WorldCover 2021 | Pemeriksaan skema kelas dan analisis jenis non-hutan |
| Hansen Global Forest Change | Validasi independen dan data urgensi kehilangan hutan |
| WDPA | Batas kawasan TNBTS |

## 3. Rencana pengolahan citra
- Mengambil seluruh citra Sentinel-2 tahun 2025 yang menutupi wilayah studi
- Membuang piksel berawan dengan Cloud Score+
- Membuat **komposit median** satu tahun (wilayah pegunungan tropis jarang bebas awan pada satu tanggal)
- Memakai 6 band yang sama dengan band *pretraining* Prithvi-EO-2.0:

| Band | Nama | Panjang gelombang |
|---|---|---|
| B2 | Blue | 492 nm |
| B3 | Green | 560 nm |
| B4 | Red | 665 nm |
| B8A | NIR narrow | 865 nm |
| B11 | SWIR 1 | 1614 nm |
| B12 | SWIR 2 | 2202 nm |

## 4. Rencana label
Label dibuat otomatis dari kesepakatan dua peta global (tanpa digitasi manual) agar objektif dan lebih bersih:

| Kelas | Rencana aturan |
|---|---|
| Hutan | Esri = pohon **dan** probabilitas pohon Dynamic World tinggi |
| Non-hutan | Esri = kelas selain pohon **dan** probabilitas pohon Dynamic World rendah |
| Diabaikan | Piksel yang kedua peta tidak sepakat — tidak dipakai melatih maupun menilai |

**Skema kelas:** direncanakan 2 kelas (Hutan / Non-hutan), mengikuti definisi deforestasi FAO (hutan berubah menjadi penggunaan lain). Skema dengan lebih banyak kelas akan diuji dulu kelayakannya dengan tingkat kesepakatan antarpeta; kelas yang labelnya tidak konsisten antarpeta tidak akan dipakai.

## 5. Rencana pembagian data
- Wilayah dibagi menjadi blok 5 × 5 km, lalu blok dibagi **70% latih / 15% validasi / 15% uji** (per blok, bukan per piksel, untuk menghindari akurasi semu akibat autokorelasi spasial)
- Citra dipotong menjadi *patch* 224 × 224 piksel (ukuran input Prithvi-EO-2.0)
- Ketimpangan kelas ditangani dengan *weighted cross-entropy* dan *oversampling* patch yang berisi non-hutan
- Augmentasi: rotasi dan *flip*
- Untuk menguji efisiensi data, model akan dilatih dengan **10%** dan **100%** data latih

## 6. Keterbatasan yang sudah diperkirakan
- Label berasal dari peta global, bukan survei lapangan
- Hanya satu komposit tahunan (2025), sehingga kemampuan multi-temporal Prithvi tidak dimanfaatkan
- Piksel yang labelnya ragu diabaikan, sehingga hasil hanya berlaku untuk piksel berlabel konsensus
