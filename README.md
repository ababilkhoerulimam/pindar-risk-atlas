<div align="center">
  <h1>pindar-risk-atlas</h1>
  <p><strong>Peta risiko gagal bayar pinjaman online berizin (TWP90) antarprovinsi di Indonesia</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Language-Python_3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Language">
    <img src="https://img.shields.io/badge/Data-OJK_%7C_BPS_%7C_Satgas_PASTI-blue?style=flat-square" alt="Data sources">
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
    <img src="https://img.shields.io/badge/Status-Analysis_complete-success?style=flat-square" alt="Status">
  </p>

  <p align="center">
    Proyek ini menggabungkan statistik pinjaman daring berizin dari OJK dan indikator sosial ekonomi dari BPS untuk membandingkan TWP90 di 38 provinsi.
  </p>
</div>

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)

## Ringkasan

TWP90 adalah porsi pinjaman yang menunggak lebih dari 90 hari terhadap total outstanding. Pada tingkat provinsi, repositori ini menghitungnya sebagai:

$$
\text{TWP90} = \frac{\text{Macet}}{\text{Outstanding}} \times 100
$$

dari tabel kualitas pembiayaan OJK. Panel akhir berisi 38 provinsi dan 40 bulan (2023-01 sampai 2026-04); empat provinsi Papua baru hanya memiliki 22 bulan. Notebook analisis memproses snapshot lokal dan menampilkan hasil hingga peta provinsi. Notebook akuisisi mengambil data mentah langsung dari sumber.

## Temuan utama

- Pada 38 provinsi, kemiskinan berkorelasi negatif dengan median TWP90 periode Mei 2025 hingga April 2026 (ρ = −0,4295, p = 0,0071). Korelasi pengangguran mendekati nol (ρ = −0,0584, p = 0,7275).
- Pada 37 provinsi tanpa DKI Jakarta, K-Means menghasilkan dua klaster dengan skor silhouette 0,306. Median TWP90 antaranggota adalah 2,048% di C1 (27 provinsi) dan 1,169% di C2 (10 provinsi).
- Peta mencakup 38 provinsi. Ambang 2% dan 3% menghasilkan 22 kategori hijau, 11 kuning, dan 5 merah. Sebanyak 15 provinsi berganti kategori saat ambang turun menjadi 1,5% dan 2,5%.

Hasil korelasi dan klaster menggambarkan asosiasi antarprovinsi pada periode pengamatan.

## Struktur repositori

- [Notebook akuisisi](notebooks/download_raw_data.ipynb) mengambil data mentah langsung dari OJK, BPS, Satgas PASTI, Refnusa, dan penyedia GeoJSON. Hasil baru disimpan di `data/raw_acquired/`.
- [Notebook analisis](notebooks/pindar_risk_atlas.ipynb) memuat pengolahan panel, eksplorasi, korelasi, klaster, dan peta.
- `data/raw/` memuat snapshot OJK, BPS, Satgas PASTI, dan GeoJSON.
- `data/clean/` memuat hasil harmonisasi, termasuk panel OJK dan indikator BPS yang dibaca notebook analisis.
- `artifacts/` memuat [laporan Word](artifacts/proposal_project_akhir.docx), [laporan PDF](artifacts/proposal_project_akhir.pdf), grafik, peta, dan tabel hasil.

## Cara menjalankan

1. Untuk mengambil data mentah baru, pasang `pip install requests beautifulsoup4 pandas pdfplumber`, lalu jalankan `notebooks/download_raw_data.ipynb`. Periksa ringkasan untuk mengetahui sumber yang gagal merespons atau menolak akses.
2. Untuk analisis, pasang paket `pip install jupyter pandas numpy scipy scikit-learn matplotlib`.
3. Untuk mereproduksi laporan, jalankan `notebooks/pindar_risk_atlas.ipynb` di Jupyter dari akar proyek atau folder `notebooks/`. Notebook analisis memakai snapshot di `data/raw/` dan dua CSV harmonisasi di `data/clean/`. Hasil akuisisi baru perlu diharmonisasi sebelum dipakai untuk memperbarui analisis.

## Data

| Sumber | Isi | Cakupan |
|---|---|---|
| OJK SJKPublic | 18 tabel LPBBTI per provinsi (konvensional dan syariah), termasuk kualitas pembiayaan | 2024-07 sampai 2026-04 (beberapa tabel sampai 2026-08) |
| OJK XLSX historis | 18 workbook statistik LPBBTI, sheet 9 per provinsi | 2022 sampai 2025 |
| OJK Direktori | 94 penyelenggara berizin (PDF Mei 2026) | snapshot |
| BPS | 10 tabel sosial-ekonomi provinsi dan UMP Refnusa | 2023 sampai 2026, berbeda per indikator |
| Satgas PASTI | daftar pinjol ilegal (PDF Oktober 2026) dan siaran pers | siaran pers sampai 2025-11 |
| Batas provinsi | GeoJSON 38 provinsi dari repositori pihak ketiga (CC BY 4.0) | statis |

Variabel BPS yang belum terbit untuk tahun terakhir diisi maju (forward-fill) per provinsi dan diberi flag `bps_ffill_annual_flag`; UMP Papua Pegunungan 2025 dipinjam dari Papua dan diberi flag `ump_imputed_flag`.

## Alur notebook analisis

1. Hitung TWP90 provinsi dari tabel kualitas pembiayaan OJK dan gabungkan indikator tahunan BPS.
2. Audit panel, periksa nilai ekstrem, dan bentuk ringkasan 12 bulan.
3. Uji asosiasi Spearman kemiskinan dan pengangguran dengan median TWP90.
4. Periksa VIF, pilih jumlah klaster, lalu bandingkan profil klaster.
5. Petakan median TWP90 dan uji sensitivitas ambang kategori.

## Batasan

- Hanya 38 provinsi, sehingga sampel kecil dan struktur cluster lemah.
- Analisis ekologis: hubungan berlaku di tingkat provinsi, bukan peminjam.
- Variabel sosial-ekonomi hampir statis, dan IPM 2025 dan 2026 serta kemiskinan dan PDRB 2026 adalah salinan tahun sebelumnya.
- TWP90 2024-07 sampai 2024-10 dari SJKPublic berbeda dari workbook XLSX resmi (outstanding 1,1 sampai 1,8% lebih rendah), dan penyebabnya belum dapat dijelaskan.
- Tidak ada desain identifikasi, jadi tidak ada klaim sebab-akibat.

## Lisensi

Dirilis di bawah lisensi MIT. Lihat berkas [LICENSE](LICENSE). Batas provinsi di `data/raw/geo/` berlisensi CC BY 4.0 (atribusi: "Indonesia GeoJSON & TopoJSON Maps (38 Provinces)" oleh denyherianto); asal-usul batasnya tidak sepenuhnya jelas, lihat `data/raw/geo/SOURCE.md`.
