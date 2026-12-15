# Aturan Pengembangan Proyek

Dokumen ini adalah kontrak kerja untuk manusia dan semua AI yang mengembangkan proyek ini. Baca seluruh dokumen sebelum mengubah file.

## 1. Identitas proyek

- Nama mata kuliah: **Design Media Publikasi (DMP-501)**.
- Prodi: **Administrasi Rumah Sakit**, semester 5.
- Bentuk produk: bahan ajar interaktif berbasis web untuk mahasiswa.
- Bahasa produk dan dokumentasi: **Bahasa Indonesia**.
- Proyek adalah situs statis: **HTML, CSS, dan JavaScript vanilla**.
- Tidak ada backend, database, autentikasi, framework, atau proses build.
- Progres belajar pengguna disimpan di `localStorage` browser.

Prioritas utama proyek adalah isi pembelajaran yang jelas, akurat, mudah dipakai, dan tetap berfungsi sebagai satu rangkaian materi 16 minggu.

## 2. Sumber kebenaran dan prioritas

Urutan prioritas:

1. Permintaan terbaru pengguna.
2. Aturan dalam file ini.
3. Struktur dan konvensi kode yang sudah ada.
4. Rekomendasi dari skill atau alat bantu.

Jika permintaan pengguna bertentangan dengan arsitektur atau merusak data pengguna, jelaskan konfliknya sebelum mengambil perubahan yang berisiko. Jangan mengarang kebutuhan yang tidak diminta.

Root proyek adalah folder yang berisi `index.html`, `assets/app.js`, dan file ini. Jangan menulis asumsi yang bergantung pada nama pengguna atau path absolut komputer tertentu.

## 3. Peta file

| Path | Fungsi |
| --- | --- |
| `index.html` | Beranda, daftar pertemuan, bobot penilaian, CPMK, dan referensi. |
| `pertemuan-01.html` sampai `pertemuan-15.html` | Materi per pertemuan. Tidak ada halaman 08 dan 16 karena berupa UTS/UAS. |
| `assets/style.css` | Seluruh design system dan komponen visual bersama. |
| `assets/app.js` | Mesin utama: jadwal, header, hero, tab, navigasi, daftar langkah, timer, kuis, progres, widget, dan daftar minggu. |
| `assets/widgets1.js` | Widget laboratorium minggu 1-6 dan sebagian widget lanjutan. |
| `assets/widgets2.js` | Widget minggu 7-10. |
| `assets/widgets3.js` | Widget minggu 11-15. |
| `.agents/skills/` | Skill pihak ketiga yang terpasang. Bukan source code aplikasi. |
| `.claude/skills/` | Salinan/skill untuk Claude. Bukan source code aplikasi. |
| `skills-lock.json` | Catatan sumber dan hash skill terpasang. |

Jangan mengubah isi skill atau `skills-lock.json` kecuali tugasnya memang memasang, memperbarui, atau menghapus skill.

## 4. Arsitektur dan perilaku yang harus dipertahankan

### Entri jadwal

`WEEKS` di `assets/app.js` adalah sumber utama nomor, judul, tipe, dan durasi pertemuan.

- Minggu 8 dan 16 bertipe `X` dan merupakan UTS/UAS.
- `teachable` mengecualikan minggu `X` dari navigasi sebelumnya/berikutnya.
- Halaman 07 terhubung ke 09, bukan ke halaman 08.
- Halaman 15 terhubung kembali ke `index.html`.

Jangan mengubah nomor, urutan, tipe, atau durasi minggu tanpa permintaan eksplisit karena perubahan tersebut memengaruhi beranda, judul, metadata, dan navigasi semua halaman.

### Metadata halaman

Setiap file pertemuan harus memiliki atribut berikut pada `<body>`:

```html
<body
  data-week="7"
  data-cpmk="6"
  data-goal="Kemampuan akhir yang terukur.">
```

- `data-week` berupa angka minggu yang ada di `WEEKS`.
- `data-cpmk` berisi nomor CPMK, misalnya `1, 5, 6`.
- `data-goal` menjelaskan kemampuan akhir secara spesifik.

### Tab konten

Konten utama berada di dalam:

```html
<main>
  <section data-tab="Teori" id="teori">...</section>
  <section data-tab="Praktikum" id="praktikum">...</section>
  <section data-tab="Latihan Sesi" id="latihan">...</section>
  <section data-tab="Kuis" id="kuis">...</section>
</main>
```

Urutan umum adalah **Teori, Praktikum, Latihan Sesi, Kuis**. Tab boleh dihilangkan jika tidak relevan secara pedagogis, seperti pertemuan 6 dan 7 yang sengaja tidak memiliki `Latihan Sesi`.

Untuk tab baru, gunakan `id` yang stabil agar tautan `#teori`, `#praktikum`, dan sejenisnya tidak berubah saat urutan tab diubah.

### Elemen yang dibuat otomatis

`assets/app.js` membuat header, hero, tab, navigasi sebelumnya/berikutnya, footer, daftar minggu, pembungkus teks langkah (`.steps/.check`, tanpa checkbox), timer tugas, dan tombol kuis.

Jangan menulis salinan manual untuk elemen-elemen tersebut di halaman pertemuan. Cukup sediakan metadata `body` dan section konten.

### Urutan script

Gunakan urutan ini pada halaman pertemuan:

```html
<script src="assets/app.js" defer></script>
<script src="assets/widgets1.js" defer></script>
<script src="assets/widgets2.js" defer></script>
<script src="assets/widgets3.js" defer></script>
```

`app.js` harus dimuat lebih dulu karena menyediakan `window.W`, helper, dan penyimpanan lokal.

## 5. Aturan data dan persistensi

Jangan mengubah format key `localStorage` tanpa kebutuhan yang jelas dan tanpa strategi migrasi.

Key yang saat ini digunakan:

- `dmp:chk:<minggu>:<grup>:<indeks>` dulu dipakai checkbox langkah; checkbox itu sudah dihapus sehingga key ini tidak lagi dibaca atau ditulis.
- `dmp:task:<minggu>:<data-id>` untuk status tugas.
- `dmp:note:<minggu>:<data-key>` untuk catatan.
- `dmp:quiz:<minggu>:<indeks>` untuk skor kuis.
- `dmp:prog:<minggu>` untuk ringkasan progres.
- `dmp:nocrt` untuk preferensi efek CRT.

Aturan praktis:

- Jangan merename `data-id`, `data-key`, kelas `.steps/.check`, atau struktur quiz jika tidak perlu.
- Langkah `.steps/.check` tidak lagi memakai checkbox; jangan menambahkannya kembali tanpa permintaan pengguna.
- Pertahankan `data-id` yang sudah ada pada `.task`.
- Satu halaman sebaiknya memakai `data-id` dan `data-key` yang unik.
- `data-min` pada tugas harus berupa angka menit yang wajar.
- Data kuis berada dalam `<script type="application/json">`; JSON harus valid dan indeks jawaban `a` berbasis nol.

Progres saat ini dihitung dari tugas berstatus selesai dan kuis yang sudah dikerjakan. Perubahan pada cara hitung progres adalah perubahan perilaku dan harus diuji pada beranda serta halaman pertemuan.

## 6. Widget interaktif

Widget didaftarkan sebagai properti global `W`, misalnya:

```js
W.namaWidget = (body, root) => {
  // render dan pasang event di sini
};
```

Placeholder di HTML:

```html
<div class="widget" data-w="namaWidget" data-title="JUDUL LAB"></div>
```

Aturan widget:

- Jangan memakai ES module `import/export`; proyek memakai script global klasik.
- Gunakan helper yang sudah ada: `$`, `$$`, `el`, `clamp`, `store`, dan `num` bila tersedia.
- Beri namespace event dan elemen internal yang cukup unik bila widget dapat muncul lebih dari sekali.
- Widget harus langsung dirender tanpa langkah build.
- Tangani input kosong atau tidak valid tanpa membuat JavaScript berhenti.
- Jangan memakai `innerHTML` untuk memasukkan data eksternal yang tidak tepercaya.
- Widget harus tetap punya teks penjelas yang bermakna bila interaksi tidak dapat dipakai.
- Setiap `data-w` yang dipakai di HTML harus memiliki fungsi `W` dengan nama yang sama.

Jika menambahkan file widget baru, tambahkan script tersebut ke halaman yang membutuhkannya. Jangan memuat script yang tidak dipakai hanya karena ada file baru.

## 7. Batas desain

Identitas visual saat ini adalah **tactical telemetry / industrial editorial**: latar hampir hitam, tipografi mono, judul tebal, garis tegas, aksen merah, indikator hijau, scanline halus, tanpa sudut membulat dan tanpa gradien dekoratif.

Pertahankan hal berikut kecuali pengguna meminta redesign:

- Token warna dan font di `:root`.
- Komponen `.wrap`, `.hero`, `.tabs`, `.grid`, `.callout`, `.widget`, `.task`, `.quiz`, `.fig`, dan `.pn`.
- Hierarki tipografi dan skala judul.
- Kerapatan visual yang konsisten dengan halaman lain.
- Efek scanline/CRT dan preferensi `nocrt`.

Aturan implementasi UI:

- Utamakan komponen dan class yang sudah ada sebelum membuat komponen baru.
- Gunakan variabel CSS, bukan warna baru yang ditulis berulang.
- Jangan menambahkan framework CSS, UI kit, animasi berat, atau dependensi CDN tanpa persetujuan.
- Inline style hanya untuk kasus dinamis atau geometri SVG yang memang memerlukannya.
- Gunakan event listener JavaScript untuk fitur baru; jangan menambah inline `onclick`.
- Pastikan tombol memiliki tipe perilaku yang jelas, label dapat dipahami, dan fokus keyboard terlihat.
- Jangan menghapus `aria-label`, `alt`, `role`, atau semantik HTML yang sudah ada.
- Uji tampilan pada lebar ponsel sekitar 360 px, tablet, dan desktop.
- Jangan membuat interaksi yang hanya dapat digunakan dengan hover.

Skill desain di `.agents/skills/` adalah alat opsional, bukan instruksi untuk mengganti gaya proyek. Jika rekomendasi skill bertentangan dengan identitas atau arsitektur yang ada, ikuti proyek.

## 8. Aturan isi pembelajaran

- Gunakan Bahasa Indonesia yang jelas, langsung, dan sesuai konteks mahasiswa Administrasi RS.
- Jaga keterkaitan teori, praktikum, latihan, kuis, dan kemampuan akhir.
- Contoh rumah sakit harus tidak menyiratkan data pasien nyata.
- Jangan mengarang angka, kutipan, sumber, standar, atau fitur aplikasi.
- Untuk informasi yang berubah seperti antarmuka Canva, ukuran platform, standar cetak, atau harga, gunakan bahasa yang menunjukkan versi/waktu dan arahkan pengguna untuk memverifikasi sumber resmi.
- Tautan eksternal harus memakai `target="_blank"` dan `rel="noopener"`.
- Jangan menyalin materi berhak cipta atau aset visual tanpa lisensi.
- Jangan mengubah bobot penilaian 40% tugas, 30% UTS, dan 30% UAS tanpa instruksi eksplisit.
- Jangan mengubah CPMK atau capaian mata kuliah tanpa instruksi eksplisit.
- Pertahankan gaya singkatan dan istilah yang sudah dipakai, termasuk CPMK, UTS, UAS, bleed, safe zone, dan PDF/X-1a.

Semua file teks harus disimpan sebagai UTF-8 dan menampilkan karakter Indonesia dengan benar.

## 9. Alur kerja perubahan

Sebelum mengedit:

1. Jalankan `git status --short --branch`.
2. Baca `AGENTS.md`, `assets/app.js`, dan file halaman yang relevan.
3. Periksa apakah perubahan menyentuh `WEEKS`, key penyimpanan, atau komponen bersama.
4. Pertahankan perubahan pengguna yang sudah ada.

Saat mengedit:

1. Ambil perubahan sekecil mungkin yang menyelesaikan tugas.
2. Gunakan ulang pola halaman dan komponen yang ada.
3. Jangan melakukan redesign, refactor besar, rename, atau format ulang seluruh file tanpa diminta.
4. Jangan menghapus konten yang tidak terkait hanya untuk "merapikan".
5. Jangan commit, push, membuat branch, atau membuka PR kecuali diminta.

Setelah mengedit:

1. Tinjau diff sendiri.
2. Jalankan pemeriksaan yang dijelaskan pada bagian verifikasi.
3. Laporkan file yang berubah, perilaku yang diverifikasi, dan hal yang belum diuji.

## 10. Alur menambah atau mengubah pertemuan

Untuk pertemuan reguler:

1. Perbarui entri terkait di `WEEKS` pada `assets/app.js`.
2. Buat atau ubah `pertemuan-NN.html`.
3. Isi `data-week`, `data-cpmk`, `data-goal`, tab, materi, referensi, dan kuis.
4. Tambahkan widget hanya jika memberi nilai pembelajaran yang nyata.
5. Pastikan link di beranda dan navigasi otomatis mengarah ke halaman yang benar.
6. Perbarui `index.html` hanya jika isi daftar mata kuliah, penilaian, CPMK, atau referensi berubah; daftar minggu dibuat otomatis.

Untuk UTS/UAS:

- Minggu 8 dan 16 saat ini tidak memiliki file halaman.
- Jangan membuat `pertemuan-08.html` atau `pertemuan-16.html` tanpa permintaan eksplisit.
- Bila halaman ujian memang diminta, sesuaikan `buildIndex`, `teachable`, tipe minggu, navigasi, dan seluruh referensi secara konsisten.

## 11. Verifikasi minimum

Tidak ada test runner atau proses build. Bukti verifikasi harus dijalankan secara manual/terarah.

Pemeriksaan statis:

```powershell
git diff --check
node --check assets/app.js
node --check assets/widgets1.js
node --check assets/widgets2.js
node --check assets/widgets3.js
```

Periksa juga:

- Semua path `href` dan `src` lokal menunjuk file yang ada.
- Semua `data-w` memiliki fungsi `W` yang terdaftar.
- JSON setiap kuis valid.
- Tidak ada ID yang duplikat dalam satu halaman.
- Semua halaman pertemuan memiliki `data-week` yang cocok dengan nama file.

Uji di static server lokal, misalnya `python -m http.server 8000`, lalu buka `http://localhost:8000/`.

Skenario manual minimum:

1. Beranda merender 16 minggu dan minggu 8/16 tampil sebagai ujian.
2. Halaman yang diubah tidak menimbulkan error di console.
3. Semua tab dapat dibuka dan deep link `#id-tab` bekerja.
4. Navigasi sebelumnya/berikutnya sesuai urutan `teachable`.
5. Minimal satu tugas, catatan, kuis, dan widget dapat dipakai; daftar langkah tampil tanpa checkbox.
6. Uji lebar 360 px dan desktop tanpa overflow atau teks terpotong yang menghalangi penggunaan.
7. Setelah reload, status `localStorage` yang relevan tetap ada.
8. Mode cetak tidak menyembunyikan konten materi.

Jika Node atau Python tidak tersedia, gunakan pemeriksaan setara yang tersedia dan jelaskan batasannya.

## 12. Definisi selesai

Suatu perubahan dianggap selesai jika:

- permintaan pengguna terpenuhi;
- tidak ada konten atau perubahan pengguna lain yang hilang;
- struktur halaman dan key data kompatibel;
- JavaScript tidak memiliki syntax error;
- halaman utama dan halaman terdampak dapat dipakai tanpa error;
- navigasi, tab, kuis, widget, dan progres yang terdampak sudah diperiksa;
- tampilan ponsel dan desktop tidak rusak;
- diff tetap terfokus;
- hasil dan batas pengujian dilaporkan dengan jujur.

## 13. Larangan singkat

- Jangan menambahkan backend atau framework untuk kebutuhan yang bisa diselesaikan di situs statis.
- Jangan melakukan redesign global saat hanya diminta memperbaiki konten atau bug.
- Jangan mengubah skill, lockfile skill, atau folder alat bantu sebagai bagian dari perubahan materi.
- Jangan mengubah key `localStorage` tanpa rencana migrasi.
- Jangan menghapus state atau konten pengguna tanpa izin.
- Jangan mengklaim sudah diuji jika belum benar-benar dijalankan.
- Jangan commit atau push tanpa instruksi.
