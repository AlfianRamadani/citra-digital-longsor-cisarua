# Project Tugas Besar B8 — Citra Digital Longsor Cisarua

**Pengolahan Citra Digital (IF2514505)** — Program Studi Informatika, Institut Teknologi Kalimantan

Pipeline deteksi longsor berbasis citra Sentinel-2 L2A di Desa Pasirlangu, Cisarua. Empat scene (Pre-Event & Post-Event) diproses dari akuisisi sampai peta final:

| Tahap | Isi |
|---|---|
| 0 | Persiapan library & reproducibility (Google Colab) |
| 1 | Akuisisi citra Sentinel-2 + poligon AOI |
| 2 | Eksplorasi dataset & audit awan resmi SCL |
| 3 | Prapemrosesan: grid UTM 48S 10 m, masking awan, koreksi radiometrik |
| 4 | Segmentasi longsor: ΔNDVI, ΔB04, ciri warna tanah |
| 5 | Ekstraksi fitur: metrik geometri (ha, m, azimut) & deskriptor CIE L\*a\*b\* |
| 6 | Representasi & pemetaan hasil akhir (GeoTIFF, GeoJSON) |
| 7 | Evaluasi: Cohen's d, ablasi metode, analisis sensitivitas ambang |

**Anggota kelompok:** Alfian Ramadani · Ahmad Rafif Rafi · James Alvaro Gavriel Pulung

## Struktur Repo

```
├── PCD_B8_Project.ipynb           # Notebook pipeline utama (Tahap 0–7)
├── PCD_B8_Project_tambahan.ipynb  # Analisis tambahan: evaluasi ground truth,
│                                  #   tekstur GLCM, deskriptor Fourier, kode rantai Freeman
├── Document/
│   └── Proposal_PCD_B8.docx       # Proposal project
└── Dataset/
    ├── Baseline/                  # Ground truth longsor (rujukan evaluasi)
    ├── geojson/                   # Poligon AOI (batas kajian)
    ├── Analytics/                 # Band Sentinel-2 per scene (B02–B08, SCL, True Color)
    │   ├── PreEvent (6 Agustus 2025)
    │   ├── PreEvent (26 Agustus 2025)
    │   ├── PostEvent (17 Februari 2026)
    │   └── PostEvent (14 Maret 2026)
    ├── Raw/                       # Pratinjau True Color per tanggal
    ├── Pengambilan Dataset/       # Dokumentasi proses pengambilan data
    └── Outputs/                   # Hasil pipeline: peta, poligon GeoJSON, mask, tabel CSV, array .npy
```

## Menjalankan

Buka `PCD_B8_Project.ipynb` di Google Colab, jalankan seluruh cell berurutan dari Tahap 0. Analisis lanjutan (ground truth, GLCM, Fourier, Freeman) ada di `PCD_B8_Project_tambahan.ipynb`. Dataset dipuat dari Google Drive (`Project PCD/Dataset`) — struktur folder di repo ini sama persis dengan versi Drive-nya, sehingga isi repo bisa langsung dipakai sebagai pengganti data Drive.

## Dependensi

`rasterio`, `geopandas`, `numpy`, `pandas`, `matplotlib`, `opencv-python`, `scipy`, `scikit-image` — dipasang otomatis di Tahap 0.
