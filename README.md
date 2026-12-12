# Deteksi Perubahan Tutupan Vegetasi menjadi Lahan Terbuka di Kawasan Food Estate Merauke (2024–2026)

Proyek Pengolahan Citra Digital (PCD) untuk mengidentifikasi, memetakan, dan menganalisis pembukaan lahan di kawasan Food Estate Kampung Wanam, Distrik Ilwayab, Kabupaten Merauke, Papua Selatan menggunakan citra satelit **Sentinel-2 L2A** (Oktober 2024 dan Agustus 2026).

---

## Identitas Kelompok

- **Kelas / Kelompok:** PCD A / Kelompok 6
- **Program Studi:** Informatika — Institut Teknologi Kalimantan
- **Tema:** Food Estate (Tema 06)

| Nama | NIM |
|---|---|
| Abbie Dzakwan Putra Setyawan | 11241001 |
| Anantha Lokantara | 11241013 |
| Yumna Azzahra | 11241090 |

---

## Latar Belakang & Rumusan Masalah

Kegiatan pembukaan lahan Food Estate di Kampung Wanam dan Wogikel, Merauke mulai berlangsung pada Agustus 2024 bersamaan dengan pembangunan jalan dan infrastruktur pendukung. Proyek ini membandingkan citra Sentinel-2 L2A sebelum/awal kegiatan (Oktober 2024) dan kondisi terbaru (Agustus 2026) untuk menjawab tiga pertanyaan utama:

1. **P1 (Luas Perubahan):** Berapa luas area (hektare) yang mengalami perubahan tutupan vegetasi menjadi lahan terbuka di AOI pada Oktober 2024 hingga Agustus 2026?
2. **P2 (Jumlah & Sebaran Petak):** Berapa jumlah petak lahan yang berubah menjadi lahan terbuka dan bagaimana pola sebaran spasialnya di dalam AOI?
3. **P3 (Keteraturan Bentuk):** Berapa persen petak yang tergolong beraturan berdasarkan nilai *compactness* dan *rectangularity*?

---

## Spesifikasi Dataset

Citra diunduh dari [Copernicus Browser](https://www.google.com/search?q=https%3A%2F%2Fbrowser.dataspace.copernicus.eu) dalam format GeoTIFF (32-bit float, reflektansi permukaan Level-2A) untuk dua tanggal pada musim kering dengan tutupan awan 0,00% di dalam AOI:

| Parameter | Oktober 2024 (T1) | Agustus 2026 (T2) |
|---|---|---|
| **Satelit / Sensor** | Sentinel-2B / MSI | Sentinel-2B / MSI |
| **Waktu Akuisisi (UTC)** | `2024-10-21 01:07:29` | `2026-08-22 01:07:19` |
| **Tile & Orbit** | T54MUS + T54MTS (Orbit R045 / 39825) | T54MUS + T54MTS (Orbit R045 / 49406) |
| **Processing Baseline** | `05.11` | `05.12` |
| **Awan di AOI (SCL)** | `0,00%` | `0,00%` |

- **Area of Interest (AOI):** `aoi_food_estate_merauke.geojson` (EPSG:4326), luas `315,28 km²` (`18,87 × 16,71 km`), pusat pada `lat -7.47342, lon 139.29526`.
- **Dimensi & Proyeksi Citra:** `1689 × 1903` piksel, ukuran piksel `9,9157 × 9,8926 m` (`98,09 m²` atau `0,009809 ha`), CRS `EPSG:32754` (WGS 84 / UTM zona 54S).
- **Area Valid Dianalisis:** `99,48%` dari AOI (`313,63 km²` / `31.363,41 ha`).
- **Kanal yang Digunakan:** `B02` (Blue, 10 m), `B03` (Green, 10 m), `B04` (Red, 10 m), `B08` (NIR, 10 m), `B11` (SWIR, 20 m), dan `SCL` (Scene Classification Layer, 20 m).

---

## Struktur Direktori Data

Notebook dijalankan di **Google Colab** dengan data tersimpan di Google Drive (`BASE_DIR = '/content/drive/MyDrive/PCD Kel 6/PCD'`):

```text
PCD/
├── aoi_food_estate_merauke.geojson
├── Oktober2024/
│   ├── B02_2024.tiff
│   ├── B03_2024.tiff
│   ├── B04_2024.tiff
│   ├── B08_2024.tiff
│   ├── B11_2024.tiff
│   └── SCL_2024.tiff
├── Agustus2026/
│   ├── B02_2026.tiff
│   ├── B03_2026.tiff
│   ├── B04_2026.tiff
│   ├── B08_2026.tiff
│   ├── B11_2026.tiff
│   └── SCL_2026.tiff
└── output/   (dibuat otomatis oleh notebook)
```

---

## Dependensi & Lingkungan Eksekusi

Pengaturan reprodusibilitas menggunakan `RANDOM_SEED = 42`. Pustaka tambahan yang dipasang di Colab:

```bash
pip install -q rasterio geopandas matplotlib-scalebar
```

Versi pustaka utama yang tercatat saat eksekusi notebook:

| Pustaka | Versi | Fungsi Utama |
|---|---|---|
| `numpy` | 2.4.6 | Operasi array citra |
| `pandas` | 2.2.3 | Pengolahan tabel atribut & statistik |
| `opencv` (`cv2`) | 4.14.0 | Filter median, morfologi, kontur, *minimum bounding box* |
| `scikit-image` | 0.25.2 | Pembanding Otsu, `regionprops`, tekstur GLCM |
| `rasterio` | 1.5.2 | Baca/tulis GeoTIFF, resampling, poligonisasi |
| `geopandas` | 1.2.1 | Pengolahan AOI, ekspor GeoJSON & GeoPackage |
| `scipy` | 1.16.3 | KDE spasial, *nearest neighbor* (`cKDTree`), filter |
| `scikit-learn` | 1.6.1 | Verifikasi metrik evaluasi (Precision, Recall, F1, IoU, OA) |
| `matplotlib` | 3.10.0 | Visualisasi grafik dan peta tematik |

---

## Alur Metodologi (Tahap 0 – Tahap 7)

1. **Tahap 0 — Persiapan:** Instalasi pustaka, mount Google Drive, setup folder `output/`, dan definisi fungsi bantu (`stretch`, `komposit`, `simpan_gambar`).
2. **Tahap 1 — Akuisisi Citra:** Pembacaan batas AOI, pengecekan konsistensi dimensi dan CRS seluruh file kanal, serta penyusunan metadata scene.
3. **Tahap 2 — Eksplorasi Dataset:** Visualisasi kanal tunggal, komposit *True Color* (`B4-B3-B2`) & *False Color* (`B8-B4-B3`), statistik deskriptif, histogram reflektansi, dan pemeriksaan tutupan awan dari layer SCL.
4. **Tahap 3 — Prapemrosesan:**
   - Masking AOI tanpa pemotongan ulang grid (`1689 × 1903`).
   - Verifikasi skala reflektansi (`0–1` float32, tanpa offset/DN tambahan).
   - Penyamaan grid ke acuan `B04` 2024 (bilinear untuk kanal spektral, *nearest neighbour* untuk `SCL`).
   - *Co-registration* dengan *phase cross-correlation* pada `B08` (geseran terukur `0,11` piksel / `1,1 m` < `0,2` piksel, sehingga citra sudah bertampalan presisi).
   - Masking awan/bayangan/cirrus dari `SCL` dengan dilasi 2 piksel serta filter median `3 × 3`.
   - Normalisasi radiometrik antartanggal menggunakan *Pseudo-Invariant Features* (PIF, `75,8%` area valid) melalui regresi linear robust.
5. **Tahap 4 — Pemrosesan & Segmentasi:**
   - Perhitungan indeks `NDVI`, `NDWI`, `MNDWI`, serta selisih $\Delta\text{NDVI}$ dan $\Delta\text{NDWI}$.
   - **Algoritma Inti #1 — Otsu Thresholding (`otsu_sendiri`):** Penentuan ambang optimal secara otomatis (`T_veg1 = 0,6807`, `T_veg2 = 0,5801`, `T_Δ = 0,2635`). Dibandingkan dengan metode *Thresholding Adaptif Lokal* (blok `151 × 151`, IoU antar-metode `0,788`); Otsu global dipilih karena lebih stabil pada blok pembukaan lahan yang luas.
   - Pemisahan badan air/genangan (`NDWI > 0` atau `MNDWI > 0,20`), pembersihan morfologi (*opening* lalu *closing* `3 × 3`), dan filter luas minimum `10` piksel (`± 0,1 ha`).
6. **Tahap 5 — Ekstraksi Fitur:**
   - **Algoritma Inti #2 — Connected Component Labeling (`ccl_sendiri`):** Implementasi *two-pass* dengan *Union-Find* konektivitas-8 (hasil array label tervalidasi identik dengan `skimage.measure.label`).
   - Ekstraksi parameter fisik (luas, keliling Crofton, panjang/lebar *minimum bounding box*, *centroid*, *aspect ratio*, *compactness*, *rectangularity*, eksentrisitas, soliditas, statistik spektral, dan tekstur GLCM).
   - Klasifikasi keteraturan petak (`rectangularity ≥ 0,75` dan `compactness ≥ 0,50`).
7. **Tahap 6 — Representasi & Deskripsi:**
   - **Algoritma Inti #3 — Kode Rantai Freeman 8-Arah (`kode_rantai_sendiri`)**, *signature* $r(\theta)$, dan Deskriptor Fourier untuk representasi batas kontur (`144/144` rekonstruksi cocok dengan kontur asli).
   - Ekspor data vektor (`GeoJSON`, `GPKG`, `CSV`) dan pembuatan peta tematik (peta perubahan, peta *centroid* & *bounding box*, serta peta kepadatan KDE).
8. **Tahap 7 — Analisis & Diskusi:** Evaluasi kuantitatif terhadap `200` sampel acak terstratifikasi (referensi SCL Sen2Cor), uji sensitivitas parameter, validasi kontekstual dengan laporan berita/lembaga, serta analisis galat dan kasus gagal.

---

## Ringkasan Hasil Utama

| Pertanyaan | Metrik / Temuan | Nilai |
|---|---|---|
| **P1** | Luas vegetasi rapat berubah menjadi lahan terbuka | **3.302,7 ha** (`10,53%` dari AOI valid) |
| **P2** | Jumlah petak lahan berubah | **144 petak** (`70` petak `< 0,5 ha`, `55` petak `0,5–5 ha`, `19` petak `> 5 ha`) |
| **P2** | Luas petak terbesar | **2.402,8 ha** |
| **P2** | Pola sebaran spasial (Indeks Clark–Evans *R*) | **0,48** (*mengelompok*, dominan di kuadran **Utara-Barat**) |
| **P2** | Puncak kepadatan KDE | `lat -7.4681, lon 139.2640` |
| **P3** | Petak tergolong beraturan | **61 / 144 petak (42,4%)**, mencakup `0,5%` (`17,9 ha`) dari total luas |
| **Evaluasi** | Kesesuaian Otsu global vs referensi SCL (200 titik) | **Precision `0,990` · Recall `0,876` · F1 `0,930` · IoU `0,868` · OA `0,925`** |

**Catatan Keterbatasan:** Pembukaan pada area savana atau vegetasi jarang dengan `NDVI 2024 ≤ 0,68` tidak tertangkap oleh syarat "vegetasi rapat 2024" (median NDVI 2024 area terlewat `0,55`), sehingga nilai `3.302,7 ha` merupakan batas bawah pembukaan vegetasi rapat di dalam AOI.

---

## Daftar File Output (`PCD/output/`)

### Data Raster, Vektor, dan Tabel
- `biner_perubahan_vegetasi_lahan_terbuka.tif` — Raster biner hasil segmentasi (`1` = lahan terbuka baru, `0` = bukan, `255` = nodata).
- `petak_perubahan.geojson` & `petak_perubahan.gpkg` — Poligon geospasial seluruh 144 petak beserta atribut lengkap (siap dibuka di QGIS/ArcGIS).
- `centroid_petak.geojson` — Titik *centroid* tiap petak perubahan.
- `atribut_petak.csv` — Tabel atribut geometris, spektral, dan tekstur GLCM seluruh petak dalam satuan fisik.
- `statistik_kanal.csv` — Statistik deskriptif tiap kanal reflektansi (2024 dan 2026).
- `sampel_validasi.csv` — 200 titik sampel acak terstratifikasi beserta label referensi SCL dan prediksi.
- `uji_sensitivitas.csv` — Hasil uji kestabilan luas dan jumlah petak terhadap variasi parameter.
- `jawaban_P1_P2_P3.csv` — Ringkasan jawaban akhir P1, P2, dan P3.

### Visualisasi & Peta Tematik
- `2_kanal_tunggal.png`, `2_komposit.png`, `2_histogram.png`, `2_scl_peta.png` — Visualisasi eksplorasi dataset.
- `3_1_mask_aoi.png`, `3_5_mask_awan.png`, `3_6_filter_median.png` — Bukti visual tahapan prapemrosesan.
- `4_1_indeks.png`, `4_2_selisih_indeks.png`, `4_4_ambang.png`, `4_5_biner_awal.png`, `4_6_pemisahan_air.png`, `4_7_morfologi.png` — Visualisasi indeks spektral, penentuan ambang Otsu, pemisahan air, dan morfologi.
- `5_5_distribusi_fitur.png` — Distribusi luas, *compactness*, dan *rectangularity* petak.
- `6_5_peta_perubahan.png` — Peta perubahan tutupan vegetasi menjadi lahan terbuka.
- `6_6_peta_centroid_bbox.png` — Peta sebaran *centroid* dan *bounding box* petak beraturan vs tidak beraturan.
- `6_7_peta_kde.png` — Peta kepadatan pembukaan lahan (*Kernel Density Estimation* berbobot luas).

---

## Cara Menjalankan Ulang Notebook

1. Siapkan folder `PCD` di Google Drive sesuai struktur direktori di atas beserta file `aoi_food_estate_merauke.geojson` dan citra GeoTIFF `Oktober2024` & `Agustus2026`.
2. Buka `PCD_Kelompok_6_Food_Estate.ipynb` di Google Colab.
3. Sesuaikan `BASE_DIR` pada sel **0.4** jika lokasi folder di Google Drive berbeda.
4. Jalankan seluruh sel secara berurutan (*Runtime → Run all*).

---

## Atribusi Data

*Contains modified Copernicus Sentinel data 2026.*
