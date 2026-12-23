# SANDIKALE Invoice Scanner

Aplikasi invoice dan pembaca nota (OCR) berbasis browser untuk **SANDIKALE – Design & Production**.

## Jalankan lokal
Buka `index.html` melalui server statis lokal (disarankan), atau deploy repository ini ke GitHub Pages.

## Deploy GitHub Pages
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/(root)**, lalu Save.
4. Tunggu proses deployment selesai. Situs akan tersedia di:
   https://sndkl-it.github.io/SNDKL-Invoice/

File `index.html` adalah entry point GitHub Pages. File `sandikale-invoice-scanner.html` dipertahankan sebagai salinan sumber bernama.

## Fitur
- Input nota JPG, PNG, WEBP, dan PDF (PDF multi-halaman).
- OCR di browser menggunakan Tesseract.js; PDF dirender dengan PDF.js.
- Scan opsional melalui endpoint Vision API yang kompatibel dengan OpenAI.
- Editor item, qty, harga satuan, jumlah otomatis atau manual.
- Data pemesan, tanggal, DP, logo, total, dan sisa pembayaran.
- Preview invoice dan cetak / simpan sebagai PDF A4.
- Draft disimpan di localStorage browser.

## Catatan keamanan dan privasi
- OCR Tesseract diproses di browser. File nota tidak diunggah ke server aplikasi oleh fitur OCR lokal.
- Jika menggunakan Vision API, gambar nota dikirim ke endpoint yang Anda masukkan. Pastikan endpoint tepercaya dan sesuai kebijakan privasi Anda.
- Jangan gunakan API key produksi langsung di aplikasi statis publik: key yang dimasukkan di browser dapat terlihat oleh pengguna/pihak yang memiliki akses ke browser. Untuk penggunaan tim/produksi, pindahkan panggilan Vision ke backend/proxy dengan autentikasi dan pembatasan biaya.
- Draft hanya tersimpan di browser/perangkat yang sama. Belum ada akun, sinkronisasi cloud, atau database bersama.
- Hasil OCR adalah perkiraan. Selalu periksa nama barang, varian, qty, dan harga sebelum menerbitkan invoice.

## Stack
HTML, CSS, JavaScript, Tesseract.js, PDF.js. Tidak memerlukan build step.
