# SANDIKALE - Invoice

Invoice instan SANDIKALE Design & Production. Versi aplikasi mengikuti paket ZIP yang diberikan.

## GitHub Pages
- File utama: `index.html`
- File `.nojekyll` disertakan untuk publikasi aset statis.
- Workflow GitHub Actions pada `.github/workflows/deploy-pages.yml` dipertahankan agar deployment otomatis tetap berjalan.

## Catatan
- Membutuhkan koneksi internet untuk memuat PDF.js, Tesseract.js, dan font.
- Hasil OCR perlu diperiksa sebelum invoice dicetak.
- Draft dan nomor nota tersimpan di browser masing-masing.
- Jangan memasukkan API key atau foto nota pelanggan ke repositori.
