# Karakter Pak Gerber: folder dan panduan pose sheet

Folder ini menampung semua gambar karakter Ir. J. Gerber untuk Paspor Penjelajah.
Gambar dasarnya dari tesis (Gambar IV.4, ilustrasi Virtual Guide).

## Yang sudah ada

| Berkas | Ukuran | Kegunaan |
|---|---|---|
| `gerber-penuh.png` | 349 × 718 | Badan utuh: hero beranda, bumper |
| `gerber-setengah-badan.png` | 349 × 400 | Potongan pinggang ke atas: halaman misi |
| `gerber-wajah.png` | 180 × 180 | Avatar bulat: pesan Pak Gerber di HP |

Ketiganya berasal dari **satu pose yang sama**, hanya dipotong berbeda.

## Pose sheet yang perlu dibuat

Semua pose memakai karakter yang sama: setelan jas three-piece krem muda, rompi, dasi cokelat zaitun, kumis tipis, rambut cokelat disisir ke belakang, sepatu cokelat, dan gaya ilustrasi 2D semi-realistis bergaris luar cokelat tua seperti `gerber-penuh.png`.

| No | Nama berkas | Pose | Dipakai di |
|---|---|---|---|
| 1 | `gerber-menyapa.png` | Melambaikan tangan kanan, tersenyum lebar | Bumper, halaman daftar |
| 2 | `gerber-menunjuk.png` | Menunjuk dengan pena ke kanan atas (pose sekarang) | Hero beranda |
| 3 | `gerber-membaca.png` | Membuka gulungan cetak biru, melihat ke bawah | Tugas pengamatan |
| 4 | `gerber-berpikir.png` | Tangan di dagu, alis terangkat | Kuis kilat |
| 5 | `gerber-bangga.png` | Mengacungkan jempol, mata menyipit karena senyum | Jawaban benar, misi selesai |
| 6 | `gerber-menyemangati.png` | Kedua telapak terbuka, ekspresi lembut | Jawaban belum tepat |
| 7 | `gerber-menghormat.png` | Mengangkat topi fedora krem, sedikit membungkuk | Kode skor, akhir tur |

## Spesifikasi teknis

- **Latar:** PNG transparan, tanpa bayangan lantai.
- **Ukuran:** tinggi sekitar 720 px, kaki menyentuh tepi bawah gambar, tanpa ruang kosong di sekeliling badan.
- **Arah badan:** sama seperti gambar sekarang (badan sedikit menghadap kanan penonton), agar posisinya konsisten di semua halaman.
- **Skala kepala:** sama di semua pose. Tumpuk dengan `gerber-penuh.png` untuk mengecek.
- **Warna:** jangan menambah warna merah.

## Contoh prompt (untuk alat pembuat gambar yang dipakai sebelumnya)

> Character pose sheet, same character as the reference image: a friendly 1920s Dutch architect in a cream three-piece suit, olive tie, thin moustache, slicked-back brown hair, brown shoes. Semi-realistic 2D comic illustration, dark brown outline, soft cel shading. Full body, transparent background, consistent proportions. Pose: [isi pose dari tabel].

Setelah berkas pose baru masuk ke folder ini, beri tahu Claude untuk memasangnya di halaman yang sesuai.
