# Progress Report Pra-UTS SIMUTEH | Alvey Reza Pahlevi (2330511030)

1. Masalah dan pengguna: penilaian mutu daun teh oleh petugas sortir kelompok tani; keluaran kelas mutu, persen bercak, dan jumlah bercak.
2. Data citra dan izinnya: 60 citra sintetis (SEED 1030), 3 kelas x 5 kondisi cahaya; rencana akuisisi foto nyata dilakukan dari atas nampan sortir dengan izin kelompok tani, tanpa wajah petugas, metadata EXIF/GPS dihapus, dan hasil overlay ditunjukkan dulu kepada mitra sebelum dipakai
3. Rangkaian praproses: {"lebar": 640, "gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "batas_tidak_rata": 0.65, "penapis": "median", "kernel": 3, "sigma": 1.0, "tajam_k": 0.0}
4. Hasil segmentasi: metode mask daun terbaik = Otsu S + dirapikan (rerata IoU 0.995,
   kondisi terburuk kontras_rendah = 0.991);
   rangkaian P7: akurasi kelas 0.983, galat persen bercak 0.161,
   galat jumlah bercak 0.17, IoU bercak 0.824.
5. Umpan balik mitra atas overlay (hasil/p7_overlay_panel.png): overlay perlu ditunjukkan kepada petugas sortir untuk memastikan batas daun, bercak yang ditandai, dan kelas mutu sesuai patokan sortir mereka; masukan itu dicatat sebelum rangkaian dipakai pada foto nyata
6. Risiko dan rencana sesudah UTS: dataset masih sintetis sehingga hasil pada foto nyata dapat menurun, terutama pada bayangan dan kontras rendah; sesudah UTS dilanjutkan ekstraksi fitur (P9), normalisasi geometri (P10), klasifikasi KNN/SVM (P11), dan CNN/transfer learning (P12), dengan evaluasi tetap dilaporkan per kondisi cahaya
