# SANDIKALE Invoice Scanner

Aplikasi invoice A4 dan pembaca nota untuk SANDIKALE – Design & Production.

## Fitur
- Layout invoice A4 mengikuti desain referensi SANDIKALE: logo, tanggal/pemesan/telepon, kontak, tabel lima kolom, watermark, total/DP/sisa, tanda tangan, dan footer.
- Editor rincian pesanan dengan nama/varian, QTY, satuan, harga satuan, dan jumlah.
- Jumlah otomatis dari QTY × harga; jumlah manual dapat dipertahankan dan baris berbeda ditandai untuk diperiksa.
- Scan JPG, PNG, WEBP, dan PDF multi-halaman. PDF teks dibaca langsung terlebih dahulu, lalu OCR Tesseract untuk halaman scan/gambar.
- Vision LLM opsional untuk nota buram.
- Draft disimpan di localStorage browser.
- Cetak atau simpan PDF ukuran A4.

## Deploy
GitHub Actions otomatis menerbitkan branch main ke GitHub Pages. Situs: https://sndkl-it.github.io/SNDKL-Invoice/

## Privasi
OCR lokal berjalan di browser. Jika Vision LLM digunakan, gambar nota dikirim ke endpoint yang dimasukkan. Jangan memasukkan API key produksi pada situs statis publik; gunakan backend/proxy tepercaya. Draft hanya tersimpan di browser/perangkat saat ini, belum tersinkron ke database cloud.

Periksa semua hasil OCR sebelum menerbitkan invoice.
