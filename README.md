# PENERAPAN ORDINARY BOOTSTRAP DAN CLUSTER BOOTSTRAP UNTUK ESTIMASI KOEFISIEN REGRESI PADA DATA PRODUKSI KOPI DI PROVINSI LAMPUNG

Repositori ini berisi analisis **Regresi Data Panel** dengan penerapan metode **Ordinary Bootstrap** menggunakan data luas areal dan produksi kopi robusta periode 2019–2023. 

## Struktur Repositori

```text
Bootstrap-Panel-Regression/
├── dataset/
│   ├── luas-areal-kopi-robusta-20192023.csv
│   └── produksi-kopi-robusta-20192023.csv
├── CodeR_1_RA.Rmd      
├── Laporan_1_RA.docs
├── PPT_1_RA.pptx
├── Poster_1_RA.pdf      # unduh raw untuk melihat
├── Video_1_RA.mp4       # unduh raw untuk melihat
└── README.md
```

## Prasyarat
Untuk menjalankan ulang analisis dari file notebook.Rmd, pastikan perangkat Anda sudah terpasang:
- R (disarankan versi terbaru)
- RStudio (opsional, namun sangat disarankan untuk menjalankan file .Rmd)
- Paket R yang digunakan di dalam notebook.Rmd (misalnya rmarkdown, plm, dplyr, ggplot2, dsb. — sesuaikan dengan library yang dipakai di script Anda).

## Cara Menjalankan
1. Clone repositori ini
```Bash
git clone [https://github.com/mftmaulana/Bootstrap-Panel-Regression.git](https://github.com/mftmaulana/Bootstrap-Panel-Regression.git)
cd Bootstrap-Panel-Regression
```

2. Buka file notebook.Rmd menggunakan RStudio.
3. Pastikan working directory berada di folder utama repositori agar path ke folder dataset/ terbaca dengan benar.
4. Pasang paket R yang belum tersedia melalui Console RStudio:
```Bash
install.packages(c("dplyr", "tidyr", "ggplot2", "knitr", "rmarkdown"))
```

5. Jalankan chunk satu per satu (Run) atau klik tombol Knit di bagian atas RStudio untuk menghasilkan ulang file
