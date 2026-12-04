# 02-Dataset-Rencana





\## Ringkasan

| Komponen | Keterangan |

|---|---|

| Citra | Sentinel-2 L2A Harmonized (10 m) |

| Area studi | TN Bromo Tengger Semeru (TNBTS) + buffer |

| Periode | \[2025] |

| Kelas | 2 kelas: Hutan / Non-hutan |

| Platform | Google Earth Engine (GEE) |



\## Sumber Data (ID di GEE)

| Data | ID GEE | Fungsi |

|---|---|---|

| Sentinel-2 | `COPERNICUS/S2\_SR\_HARMONIZED` | Citra input model |

| Esri 10m Land Cover | `projects/sat-io/open-datasets/landcover/ESRI\_Global-LULC\_10m\_TS` | Label latih |

| Dynamic World | `GOOGLE/DYNAMICWORLD/V1` | Pembentuk data uji |



\## Pelabelan

\- Kelas \*\*Trees\*\* (Esri dan Dynamic World) → \*\*Hutan\*\*; kelas lainnya → \*\*Non-hutan\*\*

\- \*\*Data latih\*\*: label Esri

\- \*\*Data uji\*\*: hanya piksel yang labelnya \*\*sama\*\* antara Esri dan Dynamic World, supaya test set lebih bersih

\- Seluruh proses otomatis di GEE, tanpa pemilihan citra atau label secara manual



\## Pra-pemrosesan

1\. Filter tanggal dan awan, lalu cloud masking

2\. Komposit median

3\. Clip ke batas TNBTS + buffer

4\. Potong menjadi patch (ukuran menyesuaikan input Prithvi-EO-2.0)



\## Akses Data

Data mentah tidak di-upload karena ukurannya besar. Link: \[isi link Google Drive]

