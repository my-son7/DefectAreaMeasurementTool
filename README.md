# Ukur Luas Cacat Kayu

Ukur luas cacat pada penampang kayu dari sebuah foto. Anda mendapat luas tiap cacat dalam cm², total luasnya, persentase cacat, dan nilai bebas cacat. Biasanya digunakan untuk mengukur luas cacat setelah pengujian sifat pemesinan kayu (wood machining properties). Bisa juga untuk kebutuhan pengukuran lain jika diperlukan.

**Buka aplikasi:** https://my-son7.github.io/DefectAreaMeasurementTool/

Aplikasi berjalan di browser HP atau laptop tanpa instalasi. Browser mengolah foto di perangkat Anda dan tidak mengirimnya ke server.

## Siapkan foto

- Letakkan acuan persegi atau persegi panjang yang ukurannya Anda tahu (bawaan 5 × 5 cm) pada bidang yang sama dengan penampang kayu.
- Garis tepi tiap cacat dengan spidol sampai tertutup. Anda juga bisa melewati langkah ini dan menjiplak cacat di aplikasi.

## Cara pakai

1. Pilih, ambil, atau seret foto ke aplikasi.
2. Isi lebar dan tinggi acuan dalam cm.
3. Tekan **Sudut acuan**, lalu tandai 4 sudut: kiri atas, kanan atas, kanan bawah, kiri bawah.
4. Tekan **Warna spidol**, lalu ketuk garisnya.
5. Tekan **Isi cacat**, lalu ketuk bagian dalam tiap cacat.
6. Tekan **Jiplak penampang** dan telusuri tepi kayu untuk mendapatkan persentase.

Buka **Detail perhitungan** untuk melihat rumus dan angkanya.

## Perbaiki hasil deteksi

| Masalah | Solusi |
| --- | --- |
| Garis terputus | Buka **Edit deteksi**, lalu pakai **Tambah manual** |
| Sebagian garis kurang gelap | Pakai **Pena ajaib tambah**: klik sekali untuk menambah area senada yang menyambung |
| Area lain ikut terdeteksi | Pakai **Hapus manual** atau **Pena ajaib hapus** |
| Cacat tanpa garis spidol | Pakai **Jiplak cacat** |

Anda bisa memilih batas luas pada tepi dalam, tengah, atau tepi luar garis spidol.

## Rumus

    Persentase cacat = (total luas cacat / luas penampang) × 100%
    Nilai bebas cacat = 100% - persentase cacat

Aplikasi mengoreksi perspektif foto memakai 4 sudut acuan (homografi).

## Pintasan keyboard

- `Ctrl+Z` urungkan, `Ctrl+Y` ulangi
- Saat menjiplak: `Enter` tutup bentuk, `Delete` hapus titik, `Shift+Delete` hapus bentuk, tombol panah geser titik

## Batasan

Ketelitian hasil bergantung pada foto dan ketepatan Anda menandai acuan. Acuan harus sebidang dengan permukaan kayu. Bandingkan beberapa hasil dengan pengukuran manual sebelum memakainya untuk data penelitian.
