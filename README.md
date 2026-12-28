# Tempat Belajar

Aplikasi web untuk belajar per mata kuliah, ala e-learning. Cukup buka `index.html` di browser, tanpa install apa-apa.

## Fitur

- **Mata kuliah**: tiap matkul punya daftar modul, flashcard, serta tugas dan ujian.
- **Halaman modul**: inti modul, penjelasan konsep, langkah pengerjaan bernomor, contoh soal, dan kartu video YouTube.
- **Latihan flashcard** dengan pengulangan berjarak (1, 3, 7, 14, lalu 30 hari).
- **Timer pomodoro** 25 atau 50 menit yang mencatat waktu belajar per matkul.
- **Heatmap aktivitas belajar** setahun terakhir, mirip grafik kontribusi GitHub.
- **Kalender dan pengingat** untuk deadline tugas, kuis, UTS, dan UAS.

## Cara menulis penjelasan modul

Di kolom "Penjelasan & cara pengerjaan":

- Baris yang diawali `## ` menjadi subjudul.
- Baris yang diawali `1. `, `2. `, dan seterusnya menjadi langkah bernomor.
- Baris yang diawali `- ` menjadi poin.
- `**teks**` menjadi tebal, dan `` `teks` `` menjadi kode.

## Penyimpanan data

Kalau dibuka di luar Claude (misalnya dari file lokal atau GitHub Pages), data tersimpan di `localStorage` browser yang dipakai. Data itu tidak ikut pindah ke perangkat atau browser lain.

## Desain

Layout terinspirasi dashboard e-learning, dengan palet Volcanic Ash: `#8338EC`, `#FB5607`, `#212529`, `#E9ECEF`.
