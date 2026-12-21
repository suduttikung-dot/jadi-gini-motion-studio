# JADI GINI Motion Studio — Final Starter v1.0.0

Aplikasi web mobile-first untuk merencanakan video edukasi pendek. Dirancang agar UI dan editor ringan di HP Android (RAM 4–8 GB). PWA dapat dipasang dari browser setelah aplikasi di-host melalui HTTPS.

## Fitur yang benar-benar tersedia
- Dashboard dan manajemen proyek video.
- Input topik dan pilihan durasi 30/60/90 detik; format kerja 9:16.
- AI Brain **Mode Demo lokal**: membuat kerangka hook, narasi, dan lima beat storyboard. Ini bukan AI cloud, bukan riset web, dan tidak memverifikasi fakta.
- Editor catatan riset, sumber, hook, naskah, dan narasi per adegan.
- Arahan visual, aksi, kamera, transisi, serta daftar aset terpisah per adegan dengan prinsip anti-PPT.
- Asset Library lokal berbasis IndexedDB untuk gambar/audio/video (maksimum 15 MB per file, target batas total 80 MB; batas nyata bergantung browser/perangkat).
- Ekspor satu proyek JSON, backup semua proyek, dan impor proyek JSON.
- PWA manifest dan service worker untuk pengalaman installable/offline setelah kunjungan pertama.

## Yang belum tersedia
- AI generatif sungguhan, pencarian sumber otomatis, atau fact-check otomatis.
- Upload/cloud sync/Supabase, multi-device sync, dan job queue.
- Image generation, TTS, perekaman VO, audio mixing, timeline motion editor, GSAP authoring UI.
- Render/ekspor video MP4/WebM. JSON adalah paket perencanaan, bukan video.
- Sinkronisasi otomatis aset ke file backup proyek. Asset Library terpisah di browser.

## Jalankan di komputer atau Termux
Persyaratan: Node.js 20+ dan npm.

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite. Untuk build produksi:

```bash
npm run build
```

Hasil situs statis ada di folder `dist/`.

## Deploy gratis melalui Cloudflare Pages
1. Buat repository GitHub baru, misalnya `jadi-gini-motion-studio`.
2. Unggah seluruh isi folder proyek ini ke root repository (bukan hanya file ZIP).
3. Masuk Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
4. Pilih repository tersebut.
5. Framework preset: **Vite**. Build command: `npm run build`. Build output directory: `dist`.
6. Klik Save and Deploy. Tunggu build selesai. Cloudflare memberi alamat `*.pages.dev`.
7. Buka alamat itu di Chrome Android. Menu ⋮ → **Tambahkan ke layar utama** atau **Install app** jika tersedia.

Catatan: layanan hosting punya ketentuan dan kuota gratis yang dapat berubah. Tidak ada server AI berbayar yang diwajibkan oleh proyek ini.

## Data dan privasi
- Proyek tersimpan pada localStorage browser; file aset tersimpan pada IndexedDB browser.
- Data tidak otomatis tersinkron ke cloud atau perangkat lain.
- Menghapus data situs/browser dapat menghapus proyek dan aset. Gunakan **Backup semua proyek** secara berkala dan simpan file aset asli terpisah.
- Jangan masukkan API key rahasia ke kode frontend atau repository publik.

## Cara penggunaan
1. Buka aplikasi → Beranda → masukkan topik, misalnya `Kenapa merica terasa pedas?`.
2. Pilih durasi 30, 60, atau 90 detik → Buat proyek.
3. Buka proyek → buat kerangka naskah & storyboard.
4. Tab Riset: isi fakta yang sudah diperiksa dan sumber rujukannya.
5. Tab Naskah: perbaiki hook dan narasi. Pastikan pembuka tetap `Jadi gini...` dan durasinya masuk akal.
6. Tab Storyboard: edit narasi tiap scene serta gunakan arahan visual, aksi, kamera, transisi, dan aset sebagai brief produksi.
7. Tab Aset: unggah logo resmi, karakter host, ilustrasi, musik, atau SFX. Aset disimpan lokal di browser.
8. Ekspor proyek JSON atau backup semua proyek sebelum membersihkan browser/perangkat.

## Prinsip produksi JADI GINI
- Video vertikal 9:16; durasi proyek maksimal 90 detik.
- Setiap adegan perlu aksi dan perubahan visual yang bermakna; hindari slideshow.
- Kamera mengikuti atau mengungkap informasi; transisi punya motivasi visual.
- Pakai aset terpisah agar dapat dianimasikan sendiri-sendiri.
- Karakter host digunakan seperlunya; visual penjelasan tetap menjadi fokus.
- Klaim, angka, dan fakta harus punya sumber yang diperiksa manusia sebelum publikasi.
