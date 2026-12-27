# SmartVidCrop Studio

Demo web interaktif untuk **pemotongan otomatis (auto-cropping) video landscape** ke rasio **1:1, 4:5, dan 9:16** tanpa pelatihan model (*zero-training*). Dibuat sebagai prototipe dari penelitian:

> *Zero-Training Saliency-Based Video Auto-Cropping: A Comparison of Clustering Methods and Temporal Stabilization* (naskah dalam proses di JUITA: Jurnal Informatika).

**Demo langsung:** [https://USERNAME.github.io/smartvidcrop-studio/](https://tgrafi.github.io/smartvidcrop-studio/)

## Fitur

- Unggah video sendiri (dianjurkan **MP4** atau **WebM**) dan lihat hasil crop langsung di browser.
- Pilihan rasio aspek: 1:1, 4:5, 9:16.
- Metode pengelompokan piksel salient: Contour, DBSCAN, K-Means.
- Metode stabilisasi: tanpa stabilisasi, causal, centred, static.
- Panel pembanding: video asli dan hasil crop berdampingan, serta perbandingan antarmetode.
- Metrik: jitter horizontal dan cakupan saliency.
- Rekam hasil crop menjadi berkas WebM.

## Cara memakai

1. Buka tautan demo di browser desktop (Chrome atau Edge).
2. Klik tombol unggah dan pilih video, atau pakai video contoh bila tersedia.
3. Pilih rasio, metode pengelompokan, dan stabilisasi.
4. Lihat hasil dan pembanding, lalu rekam bila perlu.

Seluruh pemrosesan berjalan **di browser pengguna**. Video tidak diunggah ke server mana pun.

## Catatan

- Demo ini memakai estimasi saliency yang ringan (gerakan dan kontras) agar berjalan di browser. Ini **bukan** pipeline penelitian lengkap (TransNet V1, UNISAL, HDBSCAN), sehingga angkanya tidak sama dengan hasil di naskah.
- Format selain MP4 dan WebM mungkin tidak dapat dibuka oleh browser. Ubah dulu ke MP4.
- Hasil evaluasi penelitian ada di naskah (DAVIS 2017 dan DHF1K + RetargetVid).

## Pengembang

- **M Takhlis Griska Rafi**, Teknik Informatika, Universitas Negeri Surabaya
- Pembimbing: **Dr. Yuni Yamasari, S.Kom., M.Kom.**

## Lisensi

Hak cipta © 2026 penulis. Dipublikasikan untuk keperluan akademik. Tambahkan berkas LICENSE (misalnya MIT) bila ingin dipakai ulang oleh orang lain.
