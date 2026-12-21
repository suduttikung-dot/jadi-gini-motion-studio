# AI Brain v0.2 — Demo lokal

## Aktif pada versi ini
- Membuat proyek berdasarkan topik dan durasi 30/60/90 detik.
- Generator kerangka narasi dan lima beat storyboard deterministik.
- Ruang catatan riset/fakta dan daftar sumber yang dapat diedit.
- Editor hook, naskah, narasi per adegan, serta arahan visual, aksi, kamera, transisi, dan daftar aset.
- Autosave metadata dan konten ke localStorage browser.
- Ekspor satu proyek menjadi JSON.

## Batasan yang disengaja
Mode Demo bukan model AI dan tidak melakukan pencarian web, pemeriksaan fakta, atau sitasi otomatis. Naskah awal bersifat kerangka generik dan harus disunting berdasarkan fakta serta sumber yang diperiksa. Data localStorage hanya tersedia di browser/perangkat yang sama dan dapat hilang jika data situs dibersihkan.

## Belum tersedia
AI cloud adapter/server proxy, Supabase, penyimpanan media, unggah aset persisten, image generation, TTS/rekaman suara, timeline motion interaktif, QC otomatis, render WebM/MP4, dan deployment.

## Prinsip keamanan integrasi berikutnya
Jangan menaruh API key rahasia di frontend. Integrasi provider harus melalui server-side Worker/proxy dengan secrets di environment, pembatasan penggunaan, dan validasi input/output.
