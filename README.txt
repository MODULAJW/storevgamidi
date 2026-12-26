TOKO BASURI // VGA TECH
PAKET PROYEK HASIL PENATAAN

STRUKTUR
proyek/
  index.html
  manifest.enc
  backup-asli/Arisdanaira.html
  frag/css/css-01.enc ... css-06.enc
  frag/html/html-01.enc ... html-07.enc
  frag/js/js-01.enc ... js-06.enc

CATATAN INTEGRITAS
- Isi backup-asli/Arisdanaira.html disalin byte-identik dari file unggahan.
- Isi 19 fragmen diambil langsung dari ZIP fragmen sebelumnya, tanpa mengedit isi.
- Nama file fragmen dinormalisasi menjadi nama pendek agar kompatibel dengan batas
  panjang nama file pada filesystem umum. Urutan konten tetap mengikuti urutan
  fragmen dalam ZIP sebelumnya.
- manifest.enc dibuat ulang agar semua path cocok dengan nama file baru.
- index.html menggunakan bootstrap loader yang diberikan dalam percakapan.

PENTING
Paket sudah diperiksa untuk integritas ZIP, jumlah file, JSON manifest, dan
kecocokan semua path manifest. Pemeriksaan ini tidak menjamin website bebas
error saat dijalankan di hosting karena isi fragmen dan layanan backend/Turnstile
tetap perlu diuji pada lingkungan sebenarnya.

UJI LOKAL
Jalankan server HTTP dari dalam folder proyek:
  python3 -m http.server 8080

Lalu buka:
  http://localhost:8080/index.html
