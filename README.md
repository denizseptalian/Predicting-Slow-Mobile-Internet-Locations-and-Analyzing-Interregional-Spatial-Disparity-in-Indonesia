# Kesenjangan dan Prediksi Internet Seluler Lambat di Indonesia

Prediksi lokasi internet seluler lambat dan analisis kesenjangan spasial kecepatan unduh antarwilayah di Indonesia, memakai data Ookla Open Data (kuartal III 2023 – kuartal I 2026) dan batas wilayah geoBoundaries.

*English summary: a reproducible Python workflow that measures mobile download-speed disparity across Indonesian regencies/cities (Gini, Theil, beta/sigma convergence, Moran's I, LISA) and trains a tile-level early-warning model that flags map tiles likely to fall in the slowest 25% next quarter.*

## Pertanyaan penelitian

1. Apakah kenaikan kecepatan internet seluler mengurangi ketimpangan antar kabupaten/kota?
2. Apakah wilayah yang lambat mengelompok secara geografis?
3. Dapatkah lokasi (kotak peta ±610 m) yang akan menjadi lambat dikenali lebih awal?

## Ringkasan hasil (notebook v2)

| Temuan | Hasil |
|---|---|
| Data | 519 poligon kabupaten/kota, 420.928 kotak peta, 11 kuartal |
| Median kecepatan unduh wilayah | 29,9 → 45,8 Mbps (+53,3%) |
| Selisih persentil 90 dan 10 | 18,4 → 33,5 Mbps (melebar) |
| Porsi ketimpangan antar pulau (Theil) | 9,30% → 18,25%; sekitar 82% ketimpangan ada di dalam kelompok pulau |
| Konvergensi beta | koefisien −0,2655 (n = 482, R² = 0,380): wilayah lambat tumbuh lebih cepat |
| Konvergensi sigma | kemiringan −0,0089 per kuartal, p = 0,051 (belum signifikan pada 5%) |
| Autokorelasi spasial | Moran's I = 0,376 (p = 0,001) |
| Model peringatan dini (24 fitur) | PR-AUC LightGBM terstuning 0,549; baseline kecepatan saja 0,483; regresi logistik 0,548; Random Forest 0,551 |
| Skenario peringatan dini (kotak belum lambat) | PR-AUC baseline 0,212 → 0,309 (LightGBM) / 0,319 (regresi logistik) |

Kesimpulan modelnya: empat model teratas berselisih kurang dari 0,004 PR-AUC, sehingga manfaat terbesar datang dari rekayasa fitur (riwayat, kondisi kotak, kotak tetangga), bukan dari kerumitan model.

<p align="center">
  <img src="figures/tren_kecepatan.png" width="48%" alt="Tren kecepatan unduh">
  <img src="figures/ketimpangan_theil.png" width="48%" alt="Indeks ketimpangan">
</p>
<p align="center">
  <img src="figures/lisa_klaster.png" width="48%" alt="Klaster LISA">
  <img src="figures/kalibrasi_pr.png" width="48%" alt="Kalibrasi dan kurva presisi-recall">
</p>

## Isi repositori

```
notebooks/Kesenjangan_Internet_SINTA_v2.ipynb   # seluruh alur analisis, dijalankan dari atas ke bawah
figures/                                        # grafik hasil untuk dokumentasi
requirements.txt
```

Isi notebook: unduh dan saring data, pemetaan kotak ke kabupaten/kota, agregasi per kuartal, indeks Gini/Theil dan dekomposisinya, uji konvergensi beta dan sigma, Moran's I dan LISA, klasterisasi K-Means, model peringatan dini (rekayasa fitur, penalaan Optuna, perbandingan model, ensemble, kalibrasi, ablasi fitur, horizon prediksi, kurva belajar, regresi, bootstrap, SHAP), dan dashboard Streamlit.

## Cara menjalankan

1. Buka notebook di Google Colab, atau lokal dengan Python 3.10+:
   ```bash
   pip install -r requirements.txt
   jupyter notebook notebooks/Kesenjangan_Internet_SINTA_v2.ipynb
   ```
2. Jalankan sel dari atas ke bawah. Sel unduhan akan mengambil data Ookla dan geoBoundaries ke folder `data/` (file yang sudah ada dilewati). Folder `data/` dan `output/` tidak disertakan di repositori.

## Data dan lisensi

- **Ookla Open Data** (jaringan seluler): lisensi CC BY-NC-SA 4.0, hanya untuk penggunaan nonkomersial dan wajib mencantumkan sumber. Data mentah tidak disalin ke repositori ini.
- **geoBoundaries** ADM2: batas wilayah terbuka (lihat lisensi di situs geoBoundaries).
- Grafik di `figures/` diturunkan dari data Ookla sehingga mengikuti ketentuan yang sama.
- Lisensi untuk kode belum ditetapkan; tambahkan file `LICENSE` sesuai pilihan Anda sebelum repositori dibuat publik.

## Keterbatasan

- Data berasal dari pengguna yang menjalankan uji kecepatan, jadi tidak mewakili seluruh penduduk dan tidak mencakup lokasi tanpa sinyal. Operator dan teknologi jaringan tidak dibedakan.
- Poligon nonadministratif (misalnya danau dan waduk) tidak dikeluarkan, sehingga jumlah poligon (519) lebih banyak dari 514 kabupaten/kota resmi.
- Nilai p LISA tidak dikoreksi untuk uji berganda; peta LISA bersifat eksploratif.
- Model dan konfigurasi akhir dipilih setelah melihat kinerja pada satu kuartal uji.
- Perkiraan lokasi lambat 2026-Q2 pada naskah berasal dari model tahap awal (13 fitur) dan belum dibandingkan dengan data aktual. Sel prediksinya tidak ada di notebook ini.

## Penulis

Denisa Septalian Alhamda (NPM 2506020011), Magister Teknologi Informasi, UPN "Veteran" Jawa Timur.

## Cara mengutip

Naskah sedang dipersiapkan untuk jurnal. Sebelum terbit, kutip repositori ini:

> Alhamda, D. S. (2026). *Kesenjangan dan Prediksi Internet Seluler Lambat di Indonesia* [Kode sumber]. GitHub.
