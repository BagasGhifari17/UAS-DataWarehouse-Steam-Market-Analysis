# Steam Game Market Analysis — Data Warehouse & Power BI Excel

Project Ujian Akhir Semester (UAS) mata kuliah **Data Warehouse**, Program Studi **Bisnis Digital**, Politeknik Negeri Jember.

## Identitas Mahasiswa
- **Nama:** Muhammad Bagas Ghifari
- **NIM:** E42242118
- **Program Studi:** Bisnis Digital
- **Mata Kuliah:** Data Warehouse
- **Dosen Pengampu:** Eka Yuniar, S.Kom., MMSI

## Video Presentasi (YouTube)
- **Link Video Presentasi:** [Tempel Link Video YouTube Kamu]

## Deskripsi & Ruang Lingkup Project
Project ini menganalisis strategi penetapan harga (*pricing*), agresivitas diskon, serta tingkat kepuasan pengguna pada pasar produk game digital di **Steam Store Indonesia** (mata uang IDR) berdasarkan pengambilan data (*snapshot*) tanggal **3 Desember 2026**.

Seluruh alur pengolahan data dibangun menggunakan pendekatan **Data Warehouse** dan **Business Intelligence** di Microsoft Excel:
1. **Extract (Web Scraping):** Mengumpulkan **500 baris data mentah** dari 20 halaman pencarian Steam Store Indonesia pada 5 genre utama (*Action, RPG, Strategy, Indie, Simulation*).
2. **Transform (ETL & Cleaning):** Menghapus 178 duplikasi lintas-genre berdasarkan `app_id`, membuang 2 baris tanpa harga valid, menstandarisasi format numerik (IDR, persentase diskon, dan rating), serta menambahkan kolom segmentasi (`Game_Type`, `Price_Tier`, dan `Review_Sentiment`).
3. **Load (Star Schema & Power Pivot):** Memuat **320 data game unik** dan **497 relasi multi-genre** ke dalam Data Model Excel yang terdiri dari 1 Tabel Fakta (`DW_Fact_Market`), 2 Tabel Dimensi (`DW_Dim_Game`, `DW_Dim_Genre`), dan 1 Bridge Table (`DW_Bridge_Game_Genre`), dilengkapi 4 *DAX Measures*, *PivotChart*, dan *Slicer* interaktif.

## Daftar File Repository
- `UAS_DataWarehouse_Steam.xlsx` — File kerja utama berisi koneksi Power Query, Star Schema Power Pivot, DAX Measures, dan Dashboard interaktif.
- `UAS_Data_Warehouse_Steam_Market_Revisi.pptx` — Slide presentasi analisis dan kesimpulan.
- `steam_raw.csv` — Dataset mentah hasil *web scraping* (500 baris).
- `steam_clean.csv` — Dataset bersih siap analisis (320 baris).
- `dw_fact_steam_market.csv`, `dw_dim_game.csv`, `dw_dim_genre.csv`, `dw_bridge_game_genre.csv` — Tabel pembentuk arsitektur *Star Schema*.

## Ringkasan Hasil Analisis
- **Proporsi Pasar:** Dari 320 game unik, **83,1% (266 game)** merupakan game berbayar dengan rata-rata harga **Rp281.747**, sementara **16,9% (54 game)** adalah *Free-to-Play*.
- **Budget Sweet Spot ($\le$ Rp150K):** Segmen *Budget* mencatat rata-rata rating positif tertinggi sebesar **90,5%**, sedangkan segmen *Premium* (> Rp400K) turun menjadi **81,5%**.
- **Paradoks Free-to-Play:** Game gratis meraih volume ulasan ~3x lipat lebih tinggi dibanding game berbayar (rata-rata 173,2 ribu ulasan), namun memiliki rata-rata rating positif terendah (**74,8%**).
- **Strategi Diskon:** Sebanyak **39,5% (105 dari 266 game berbayar)** sedang diskon dengan rata-rata potongan **49,4%**, dipimpin oleh genre *Action* dan *Strategy*.
