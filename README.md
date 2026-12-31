# KFR Rehabilitation Management Center

Portal tatalaksana rehabilitasi KFR: 109 kondisi, 113 latihan, 61 modalitas dan intervensi, serta generator program rehabilitasi.

**Alat bantu belajar dan penyusunan program.** Isi belum divalidasi oleh klinisi dan belum diuji pada pasien. Keputusan terapi tetap pada dokter penanggung jawab.

- Tombol **EN/ID** di kanan atas mengganti bahasa seluruh portal. Perhitungan dan pilihan terapi sama pada kedua bahasa. Judul rujukan dan tulisan pengguna tidak diterjemahkan. Terjemahan belum ditinjau klinisi.
- `index.html` memuat seluruh portal dan dapat dibuka tanpa internet setelah diunduh.
- Tautan instrumen membuka [KFR Clinical Assessment & Scoring Center](https://github.com/irawanadis/kfr-assessment-center). Alamatnya dapat diubah di halaman **Tentang**.
- Data pasien hanya disimpan di tab yang sedang dibuka dan tidak dikirim ke mana pun. Jangan menulis nama atau nomor rekam medis.
- Sumber dosis dan nomor halaman buku ada di bagian **Referensi** tiap halaman. Bagian **Catatan dari buku ajar** memuat 370 catatan untuk 109 kondisi dan 30 intervensi dari Braddom edisi 7, Kisner edisi 7, Cuccurullo edisi 4, serta dua dokumen PERDOSRI (Asesmen dan Prosedur 2012, Panduan Rehabilitasi Stroke 2014), ditulis ulang dengan nomor halaman cetak. Bagian **Obat, alat, dan tindakan yang mengubah program** memuat 72 catatan pada 26 kondisi, masing-masing dengan rujukannya.
- Gambar latihan, peta tubuh, dan pemasangan modalitas berbentuk 3D interaktif. Bila peramban tidak mendukung WebGL, portal menampilkan gambar 2D. Ilustrasi bersifat skematis. Mesin 3D: [Three.js](https://threejs.org) r128, lisensi MIT. Ikon: [Phosphor Icons](https://phosphoricons.com), lisensi MIT.

## Generate dari foto status

- Halaman `#/foto` membaca foto status pasien menjadi isian generator. Dokter menutup identitas, memeriksa hasil bacaan, dan menjawab butir keselamatan sebelum program dibuat.
- AI hanya menyalin isi foto. Program, dosis, dan larangan tetap disusun oleh mesin generator yang sama. Pernyataan stabil, persetujuan dokter, dan izin operator tidak pernah diisi dari foto.
- Pembacaan otomatis berjalan pada salinan portal di Claude (akun Claude pengguna, perlu internet). Pada GitHub Pages tersedia tautan ke salinan itu dan cara manual.
- Foto hanya dikirim setelah tombol Baca foto ditekan dan tidak disimpan oleh portal. Ketepatan bacaan tulisan tangan belum diukur.
