# CV Digital — Fachri Hamzah Pulungan

Website CV pribadi: **https://porto.fachriezh.my.id**

Halaman statis (HTML + Tailwind CSS via CDN) dengan mode gelap/terang, di-host gratis di GitHub Pages.

## Isi

| File/folder | Fungsi |
|---|---|
| `index.html` | Halaman website |
| `Fachri-Hamzah-Pulungan-CV.pdf` | CV versi PDF (tombol "Unduh CV") |
| `cv-pdf/cv.html` | Sumber CV PDF, lihat `cv-pdf/README.md` untuk cetak ulang |
| `assets/` | Foto, gambar proyek, sertifikat, favicon, gambar pratinjau link |
| `CNAME` | Domain kustom untuk GitHub Pages |

## Cara update

1. Edit `index.html` (dan `cv-pdf/cv.html` kalau isi CV berubah, lalu cetak ulang PDF-nya).
2. Simpan ke GitHub:

```powershell
git add -A
git commit -m "Update CV"
git push
```

3. Tunggu ±1 menit, lalu buka https://porto.fachriezh.my.id dan tekan Ctrl + F5.
