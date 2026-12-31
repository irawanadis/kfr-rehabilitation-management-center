# KFR Rehabilitation Management Center

Portal tatalaksana rehabilitasi KFR: 109 kondisi, 113 latihan, 61 modalitas dan intervensi, serta generator program rehabilitasi.

**Alat bantu belajar dan penyusunan program.** Isi belum divalidasi oleh klinisi dan belum diuji pada pasien. Keputusan terapi tetap pada dokter penanggung jawab.

- Tombol **EN/ID** di kanan atas mengganti bahasa seluruh portal. Perhitungan dan pilihan terapi sama pada kedua bahasa. Judul rujukan dan tulisan pengguna tidak diterjemahkan. Terjemahan belum ditinjau klinisi.
- `index.html` memuat seluruh portal dan dapat dibuka tanpa internet setelah diunduh.
- Tautan instrumen membuka [KFR Clinical Assessment & Scoring Center](https://github.com/irawanadis/kfr-assessment-center). Alamatnya dapat diubah di halaman **Tentang**.
- Data pasien hanya disimpan di tab yang sedang dibuka dan tidak dikirim ke mana pun. Jangan menulis nama atau nomor rekam medis.
- Sumber dosis dan nomor halaman buku ada di bagian **Referensi** tiap halaman. Bagian **Catatan dari buku ajar** memuat 370 catatan untuk 109 kondisi dan 30 intervensi dari Braddom edisi 7, Kisner edisi 7, Cuccurullo edisi 4, serta dua dokumen PERDOSRI (Asesmen dan Prosedur 2012, Panduan Rehabilitasi Stroke 2014), ditulis ulang dengan nomor halaman cetak. Bagian **Obat, alat, dan tindakan yang mengubah program** memuat 72 catatan pada 26 kondisi, masing-masing dengan rujukannya.
- Gambar latihan, peta tubuh, dan pemasangan modalitas berbentuk 3D interaktif. Bila peramban tidak mendukung WebGL, portal menampilkan gambar 2D. Ilustrasi bersifat skematis. Mesin 3D: [Three.js](https://threejs.org) r128, lisensi MIT. Ikon: [Phosphor Icons](https://phosphoricons.com), lisensi MIT.
- Menu **Modalitas**, lalu **Mekanisme fisiologis modalitas**, memuat perbandingan 16 modalitas, dasar fisiologi, dan tanya jawab ujian. Tiap halaman modalitas memuat urutan mekanisme bernomor halaman buku dan animasi 3D empat tahap.
- Menu **Intervensi lain**, lalu **Cara kerja intervensi lain**, memuat perbandingan 45 intervensi dan tanya jawab ujian. Tiap halaman intervensi memuat urutan mekanisme bernomor halaman buku dan animasi 3D empat tahap.
