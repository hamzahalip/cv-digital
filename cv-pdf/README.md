# Sumber CV PDF

`cv.html` adalah sumber untuk `../Fachri-Hamzah-Pulungan-CV.pdf` (tombol "Unduh CV" di website).

Kalau isi CV berubah:

1. Edit `cv.html`.
2. Cetak ulang ke PDF dari folder `cv_digital` (PowerShell):

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf="$PWD\Fachri-Hamzah-Pulungan-CV.pdf" "$PWD\cv-pdf\cv.html"
```

Atau buka `cv.html` di Chrome/Edge, tekan Ctrl+P, pilih "Save as PDF", ukuran A4, matikan "Headers and footers".

Ingat untuk mengubah isi di `index.html` juga supaya website dan PDF tetap sama.
