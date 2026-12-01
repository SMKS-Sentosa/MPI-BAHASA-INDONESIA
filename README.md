# Membaca Kritis Teks Prosedur — MPI Bahasa Indonesia SMKS Sentosa

Media Pembelajaran Interaktif (MPI) **Bahasa Indonesia kelas XI (Fase F)**, elemen **Membaca dan Memirsa**, materi **Teks Prosedur** dengan konteks dunia kerja kesehatan.

- **Sekolah:** SMKS Sentosa (Cilawu, Garut)
- **Guru:** Rika Andriani, S.Pd., Gr.
- **Waktu:** 2 JP (90 menit)
- **Model:** Problem Based Learning (PBL)
- **Dasar:** KKTP Bahasa Indonesia Kelas XI, TP 11.1.1–11.1.3, dan KKTP elemen Membaca. MPI ini dirancang **tanpa unsur AI**.

## Alur siswa

| Level | Halaman | Indikator |
|---|---|---|
| 0 | Beranda: identitas, tujuan, peta belajar | — |
| 1 | Cek Kesiapan: kuis prasyarat + tes awal, *Pojok Ingat Lagi* | Diagnostik |
| 2 | Pemantik: menyusun ulang poster SOP cuci tangan yang teracak | Orientasi masalah |
| 3 | Materi Pembelajaran: 9 subbab (pengertian, jenis, struktur, kaidah kebahasaan, tersurat/tersirat, evaluasi, membandingkan, contoh analisis, kesalahan umum), cek pemahaman, permainan kaidah | 1–5 |
| 4 | Membaca Aktif: teks *Cara Mengukur Tekanan Darah* (tentukan struktur, ketuk kaidah kebahasaan, pertanyaan tersurat/tersirat) | 1 & 2 |
| 5 | Cermati Informasi: menilai draf teks *Membuat Larutan Oralit* yang berisi kekeliruan, menemukan langkah hilang, menyusun teks perbaikan | 3 |
| 6 | Membandingkan Teks: poster, SOP klinik, dan artikel eksplanasi | 4 & 5 |
| 7 | LKPD Kelompok: luka bakar ringan / APD / termometer digital; unduh laporan PNG | 1–5 |
| 8 | Evaluasi: 10 soal format AKM, rubrik KKTP (skala 1–4), kode hasil | 1–5 |
| 9 | Refleksi & tindak lanjut: remedial per indikator atau pengayaan teks lintas bidang + ulasan berbasis bukti | Tindak lanjut |

## Penilaian (sesuai KKTP)

- Persentase benar per aspek diubah ke skor 1–4: **0–40% = 1, 41–60% = 2, 61–80% = 3, 81–100% = 4**.
- Ada tiga aspek:
  - Pemahaman Isi Teks (indikator 1–2)
  - Evaluasi & Penalaran Kritis (indikator 3–4)
  - Kaitan dengan Konteks SMK (indikator 5)
- **Mencapai KKTP** bila skor Pemahaman ≥ 3 dan aspek lain ≥ 2, **atau** rata-rata skor ≥ 2,75. Aspek *Penggunaan Media AI* tidak dipakai.

## Mode Guru

Buka `guru.html` dengan PIN `1234` (ubah konstanta `PIN` di `js/guru.js`). PIN ini hanya penghalang ringan, bukan pengamanan sungguhan. Tabnya:

- **Presentasi:** semua level dengan label MODE GURU, dan pilihan kasus LKPD.
- **Keselarasan KKTP:** pemetaan TP, kriteria, rubrik, dan tindak lanjut ke aktivitas MPI.
- **Rekap Nilai:** tempel kode hasil siswa, lalu lihat skor rubrik per aspek dan unduh CSV.
- **Kunci & Pembahasan:** jawaban semua soal dan aktivitas, Level 1–9.
- **Panduan.**

## Menjalankan & membagikan

Semua file berupa HTML, CSS, dan JavaScript biasa, tanpa instalasi.

1. Buka **Settings → Pages**, pilih *Deploy from a branch*, lalu pilih `main` dan folder `/ (root)`.
2. Situs akan tersedia di `https://<organisasi>.github.io/<nama-repo>/`.

Setelah dibuka sekali, materi bisa dipakai offline. Progres siswa hanya tersimpan di perangkat masing-masing. Data progres dan cache offline memakai nama tersendiri, sehingga tidak bentrok dengan MPI lain di domain yang sama.

## Struktur folder

```
index.html, guru.html     halaman siswa & Mode Guru
css/style.css             tampilan
js/data.js                identitas, indikator, rubrik KKTP, teks bacaan, kasus LKPD
js/soal.js                soal prasyarat, tes awal, evaluasi, remedial, kode hasil
js/widgets.js             komponen: dokumen teks, susun ulang, ketuk kata, permainan
js/ui.js, app.js, quiz.js navigasi, tampilan umum, mesin kuis AKM
js/extras.js              suara petunjuk & glosarium
js/guru.js                Mode Guru
js/screens/*.js           satu file per level
```

Teks bacaan dan soal dapat diubah di `js/data.js` dan `js/soal.js`. Setelah mengubah file, naikkan `VERSION` di `sw.js`.
