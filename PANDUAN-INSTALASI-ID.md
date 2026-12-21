# Panduan Instalasi & Penggunaan JADI GINI Motion Studio

## A. Cara paling praktis dari HP Android
Aplikasi ini adalah **Web App/PWA**, jadi tidak dipasang melalui Play Store. Aplikasi perlu di-host terlebih dahulu agar bisa dibuka lewat alamat HTTPS dan ditambahkan ke layar utama.

### 1. Siapkan hosting
Cara gratis yang disiapkan di proyek ini adalah GitHub + Cloudflare Pages.

- Buka GitHub melalui Chrome dan buat akun jika belum punya.
- Buat repository baru dengan nama `jadi-gini-motion-studio`.
- Unggah seluruh isi folder proyek ke root repository. Pastikan `package.json`, `index.html`, `src/`, `public/`, dan `vite.config.ts` berada di root.
- Buka Cloudflare Dashboard, pilih **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
- Hubungkan GitHub, lalu pilih repository tadi.
- Isi konfigurasi:
  - Framework preset: `Vite`
  - Build command: `npm run build`
  - Build output directory: `dist`
- Tekan **Save and Deploy**. Tunggu sampai status deployment berhasil.
- Buka URL `https://nama-proyek.pages.dev` yang diberikan Cloudflare.

Jika memakai layanan hosting lain, hasil build harus dipublikasikan dari folder `dist`.

### 2. Pasang sebagai aplikasi di Android
- Buka URL aplikasi di Google Chrome.
- Tekan menu titik tiga (⋮).
- Pilih **Install app** atau **Tambahkan ke layar utama** (nama menu bisa berbeda).
- Konfirmasi. Ikon JADI GINI akan muncul di layar utama.
- Buka ikon tersebut seperti aplikasi biasa.

PWA memerlukan HTTPS. Service worker menyimpan aset aplikasi untuk penggunaan offline setelah kunjungan awal, tetapi proses deploy dan kunjungan pertama tetap memerlukan internet.

## B. Cara menjalankan dari Termux (opsional)
Gunakan cara ini hanya jika nyaman memakai terminal. Untuk HP RAM 4–8 GB, build dilakukan sekali dan jangan membuka banyak aplikasi berat bersamaan.

1. Pasang Termux dari sumber resminya.
2. Ekstrak ZIP proyek ke folder yang mudah ditemukan.
3. Buka Termux, masuk ke folder proyek (sesuaikan jalurnya), lalu jalankan:

```bash
pkg update && pkg install nodejs-lts
cd /sdcard/Download/jadi-gini-motion-studio-final
npm install
npm run dev -- --host 0.0.0.0
```

4. Buka alamat lokal yang dicetak Vite, biasanya `http://localhost:5173` pada browser HP.
5. Untuk membuat build statis:

```bash
npm run build
```

Folder hasilnya bernama `dist`. Alamat localhost hanya dapat diakses pada perangkat yang menjalankan server dan tidak otomatis menjadi aplikasi online.

## C. Cara memakai studio

### 1. Buat proyek
- Masuk ke Beranda.
- Ketik satu topik yang ingin dijelaskan, contoh: `Kenapa merica terasa pedas?`
- Pilih durasi 30, 60, atau 90 detik.
- Tekan **Buat proyek**.

### 2. Buat kerangka
- Buka proyek yang baru dibuat.
- Tekan **Buat kerangka naskah & storyboard**.
- Sistem membuat contoh hook, naskah awal, dan lima bagian storyboard.

**Penting:** ini Mode Demo lokal. Kalimat yang dihasilkan adalah kerangka kreatif, bukan hasil riset. Jangan langsung memublikasikannya sebagai fakta.

### 3. Isi riset
- Buka tab **Riset**.
- Tulis fakta dan mekanisme yang telah diperiksa.
- Catat sumber: judul, organisasi/penulis, URL, atau referensi buku/jurnal.
- Hapus atau ubah klaim yang belum bisa dibuktikan.

### 4. Edit naskah
- Buka tab **Naskah**.
- Pertahankan pembuka khas `Jadi gini...`.
- Sesuaikan kalimat dengan fakta dan target durasi.
- Baca dengan suara normal untuk menguji apakah narasi cukup singkat.

### 5. Edit storyboard
- Buka tab **Storyboard**.
- Setiap scene memuat narasi, visual, aksi, gerak kamera, transisi, dan kebutuhan aset.
- Ubah narasi per adegan agar sinkron dengan urutan visual.
- Terapkan prinsip Bang Motion: adegan terasa hidup, ada aksi bermakna, kamera mengungkap informasi, dan transisi mengikuti gerak. Hindari adegan yang hanya mengganti teks/gambar seperti presentasi.

### 6. Kelola aset
- Buka tab **Aset** → **Pilih file**.
- Unggah logo resmi, karakter host, gambar pendukung, audio, musik, atau SFX.
- File tersimpan di browser/perangkat tersebut, bukan cloud.
- Unduh aset jika ingin menyalin file keluar. Jangan menghapus data browser sebelum membuat salinan.

### 7. Simpan dan pindahkan proyek
- Proyek tersimpan otomatis di browser yang sama.
- Di halaman Proyek tekan **Backup semua proyek** untuk mengunduh JSON.
- Gunakan **Impor JSON** untuk memasukkan proyek yang pernah diekspor.
- Ekspor proyek aktif dari ikon unduh pada detail proyek.
- Backup JSON proyek tidak menyertakan file aset; unduh aset penting satu per satu dari Asset Library.

## D. Batas kemampuan versi ini
Versi 1.0 adalah studio perencanaan dan pengelolaan bahan produksi. Versi ini belum menghasilkan video final, belum membuat gambar AI, belum punya suara AI/TTS, belum punya timeline animasi, dan belum melakukan riset otomatis. Tahap tersebut memerlukan integrasi layanan tambahan dan/atau engine render cloud. Tidak ada klaim bahwa semua layanan AI dapat digunakan gratis tanpa batas.
