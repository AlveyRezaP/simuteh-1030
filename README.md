# SIMUTEH — Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra

Portofolio Praktikum Computer Vision P1–P12, Program Studi Teknik Informatika,
Universitas Muhammadiyah Sukabumi, Tahun Akademik 2026/2027.

- **Nama:** Alvey Reza Pahlevi
- **NIM:** 2330511030 (SEED dataset = 1030, empat digit terakhir NIM)
- **Kelas:** TI-7A
- **Dosen:** Asriyanik, M.T.
- **Repository:** https://github.com/AlveyRezaP/simuteh-1030
- **Tag versi terakhir:** `v0.8-cnn`

## Ringkasan studi kasus

SIMUTEH adalah sistem pemeriksaan mutu daun teh berbasis citra untuk membantu
petugas sortir kelompok tani teh rakyat di Kabupaten Sukabumi. Masukannya foto
daun teh di atas nampan sortir yang diambil dari atas dengan telepon genggam.
Keluaran sistem adalah kelas mutu **Sehat / Bercak Ringan / Bercak Berat**
beserta persentase luas bercak terhadap luas daun. Sistem ini bersifat alat
bantu pengambilan keputusan; keputusan akhir tetap berada pada petugas sortir.

Dataset yang dipakai bersifat sintetis: 60 citra 640×480 (3 kelas × 20 citra,
5 kondisi cahaya) untuk P1–P10, dan 300 citra tahap 2 (SEED + 1, dibagi
60/20/20 secara berstrata untuk latih/validasi/uji) untuk P11–P12. Dataset
dapat dibangkitkan ulang dengan `src/buat_dataset_sintetis.py`.

Rangkaian pengolahan yang dibangun bertahap: akuisisi dan ruang warna (P2),
praproses histogram dan penapisan (P3–P4), deteksi tepi Canny (P5), morfologi
dan pengukuran bercak (P6), segmentasi mask daun dan watershed (P7),
ekstraksi fitur bentuk/warna/tekstur/titik kunci (P9), transformasi geometri
dan pencocokan citra (P10), klasifikasi KNN dan SVM berbasis fitur rekayasa
(P11), serta CNN dan transfer learning MobileNetV2 (P12). P8 adalah UTS
sehingga tidak ada praktikumnya.

## Hasil akhir

Perbandingan pendekatan pada data uji tahap 2 (F1 makro uji):

| Pendekatan | F1 makro uji |
|---|---:|
| SVM fitur rekayasa (P11) | **1,000** |
| Transfer learning MobileNetV2, fine-tuning (potongan daun) | 0,915 |
| Transfer learning MobileNetV2, citra utuh tanpa potong | 0,932 |
| CNN dari awal | 0,506 |
| CNN + augmentasi | 0,288 |

Keputusan pendekatan akhir proyek: **SVM berbasis fitur rekayasa (P11) sebagai
pendekatan utama saat ini**, karena paling akurat dan paling hemat data pada
dataset yang tersedia; transfer learning MobileNetV2 disiapkan sebagai
pembanding apabila data nyata bertambah.

Catatan kejujuran hasil: skor SVM 1,000 diperoleh pada data sintetis dari
generator yang sama, sehingga **tidak boleh diklaim sebagai akurasi di
kebun**. Validasi pada foto daun nyata tetap diperlukan sebelum sistem dipakai
di lapangan.

Berkas model transfer learning `model_tl_p12.keras` (sekitar 23 MB) tidak
disertakan di repository ini agar push tetap ringan; berkas tersebut tersedia
di dalam ZIP portofolio pengumpulan LMS
(`Portofolio_CV_2330511030_AlveyRezaPahlevi.zip`, folder `07_P12`).

## Isi repository

- `notebook/` — notebook praktikum yang sudah dijalankan dari awal tanpa
  galat: `B1_lingkungan`, `B2_citra_warna`, `B3_histogram`, `B4_penapisan`,
  `B5_praproses`, `P5_tepi`, `P6_morfologi`, `P7_Segmentasi_2330511030`,
  `P9_Fitur_2330511030`, `P10_Geometri_2330511030`,
  `P11_Klasifikasi_2330511030`, `P12_CNN_2330511030`.
- `src/` — modul Python bersama: `buat_dataset_sintetis.py`, `praproses.py`,
  `utils_cv.py`, `utils_tepi.py`, `bercak.py`, `utils_segmentasi.py`,
  `segmentasi.py`, `fitur.py`, `geometri.py`, `simulasi.py`,
  `klasifikasi.py`, `_buat_tahap2.py`.
- `hasil/` — tabel, parameter, dan gambar hasil tiap pertemuan
  (CSV/JSON/PNG/MD), termasuk `p12_perbandingan.csv` dan
  `p12_keputusan_pendekatan.csv`.
- `laporan/` — laporan dan slide evaluasi P1–P4, laporan dan slide P5–P6,
  progress report P7, dan logbook.
- `requirements.txt` — dependensi Python.

## Cara menjalankan

Notebook dirancang untuk Google Colab: buka notebook dari folder `notebook/`,
jalankan **Runtime > Restart session and run all**. Sel identitas memasang
Google Drive dan memakai folder kerja `simuteh-Pxx-1030` per pertemuan.
Untuk P12 disarankan runtime GPU (T4). Di luar Colab, pasang dependensi
dengan `pip install -r requirements.txt`.

## Riwayat versi

- `v0.1-praproses` — praproses (P1–P4)
- `v0.2-tepi` — deteksi tepi (P5)
- `v0.3-morfologi` — morfologi dan pengukuran bercak (P6)
- `v0.4-segmentasi` — segmentasi (P7)
- `v0.5-fitur` — ekstraksi fitur (P9)
- `v0.6-geometri` — transformasi geometri dan pencocokan (P10)
- `v0.7-klasifikasi` — klasifikasi KNN dan SVM (P11)
- `v0.8-cnn` — CNN dan transfer learning (P12), versi terakhir

## Keterbukaan bantuan AI

Sebagian pengerjaan portofolio ini dibantu alat AI generatif secara
bertanggung jawab, antara lain untuk memeriksa konsistensi angka antarberkas,
merapikan kode dan jawaban analisis, serta menyusun dokumentasi. Kode dan
hasil akhir telah dijalankan ulang dan diperiksa oleh penulis, dan penulis
bertanggung jawab atas isi repository ini.
