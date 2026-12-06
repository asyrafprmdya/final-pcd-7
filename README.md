# Restorasi Citra Digital Low-Light: Komparasi Metode HSV, Spasial-HSV, dan Bilateral-HSV

Repositori ini berisi kode eksperimen untuk studi komparatif kuantitatif empat skema restorasi citra digital *low-light* berbasis Pengolahan Citra Digital (PCD) klasik tanpa pelatihan model (*non-deep learning*). Eksperimen dilakukan untuk memisahkan kontribusi peningkatan kecerahan pada kanal V (ruang warna HSV) dari kontribusi tahap penyaringan derau (*denoising*) menggunakan dataset berpasangan **LOLv2-real**.

## Skema Restorasi

Seluruh skema dievaluasi pada 100 pasang citra uji dengan nilai gamma global optimal ($\gamma = 0.20$) yang disetel terpisah pada 689 pasang data latih:

| Skema | Tahapan & Parameter | Tujuan | 
| ----- | ----- | ----- | 
| **Baseline (CLAHE)** | CLAHE pada kanal L ruang CIE L*a*b\* (`clipLimit=3.0`, `tileGridSize=(8, 8)`) | Pembanding standar tanpa filter | 
| **HSV (Kontrol)** | Konversi BGR ke HSV, koreksi gamma kanal V ($\gamma = 0.20$), kembali ke BGR | Mengisolasi efek koreksi kanal V | 
| **Spasial-HSV (Median)** | Median blur $3\times3$ pada BGR, lalu skema HSV | Menekan derau sebelum penguatan kanal V | 
| **Spasial-HSV (Gaussian)** | Gaussian blur $3\times3$ ($\sigma = 0.5$) pada BGR, lalu skema HSV | Menekan derau sebelum penguatan kanal V | 
| **Bilateral-HSV** | Bilateral filter ($d = 9$, $\sigma_{color} = \sigma_{space} = 75$) pada BGR, lalu skema HSV | Menekan derau sambil menjaga tepi objek | 

## Dataset

* **Sumber:** Dataset `LOLv2-real` diambil dan digunakan dari Kaggle: [Low-Light Image Enhancement Datasets (LOLv2-real)](https://www.kaggle.com/datasets/alenken/low-light-image-enhancement-datasets?select=LOLv2-real) (`alenken/low-light-image-enhancement-datasets`)

* **Jumlah:** 789 pasang citra *low-light* dan *normal-light* (ground truth) beresolusi $600 \times 400$ piksel

* **Pembagian Data:** Menggunakan *official split* bawaan dataset (689 pasang data latih untuk *tuning* $\gamma$, 100 pasang data uji untuk evaluasi)

## Dependencies

Eksperimen dijalankan menggunakan **Python 3.10+** dengan pustaka berikut:

* `opencv-python` (diuji pada v5.0.0) - pemrosesan citra, konversi ruang warna, dan filter

* `numpy` (diuji pada v2.2.6 / v2.4.6) - operasi array dan perhitungan MSE/PSNR

* `pandas` (diuji pada v2.2.3) - agregasi metrik dan ekspor CSV

* `scikit-image` - perhitungan metrik SSIM (`structural_similarity`)

* `scipy` - uji statistik *Wilcoxon signed-rank*

* `matplotlib` - visualisasi komparasi citra dan grafik MSE/PSNR

* `kagglehub` - pengunduhan otomatis dataset dari Kaggle

Instalasi cepat:

```bash
pip install opencv-python numpy pandas scikit-image scipy matplotlib kagglehub
```

## Cara Menjalankan

1. Clone repositori ini dan pastikan seluruh *dependencies* sudah terpasang.

2. Buka `eksperimen_artikel_pcd_2.ipynb` di Jupyter Notebook atau Google Colab.

3. Jalankan seluruh sel secara berurutan. Dataset LOLv2-real akan diunduh otomatis melalui `kagglehub` (diperlukan login/token Kaggle jika belum terautentikasi).

4. Hasil eksperimen akan tersimpan di direktori `output/` (termasuk file CSV metrik, gambar komparasi `komparasi_citra.png`, grafik `bar_chart.png`, citra hasil restorasi, dan arsip `hasil_eksperimen.zip`).

## Ringkasan Hasil (100 Citra Uji, $\gamma = 0.20$)

| Skema | MSE (Mean $\pm$ Std) | PSNR (dB) | SSIM | Waktu (ms/citra) | 
| ----- | ----- | ----- | ----- | ----- | 
| **Spasial-HSV (Gaussian)** | **1716.83** $\pm$ **833.74** | **16.27** $\pm$ **2.09** | 0.4882 $\pm$ 0.0973 | 6.68 | 
| **Spasial-HSV (Median)** | 1734.11 $\pm$ 846.65 | 16.23 $\pm$ 2.11 | 0.5093 $\pm$ 0.0918 | 6.25 | 
| **Bilateral-HSV** | 1761.21 $\pm$ 905.06 | 16.21 $\pm$ 2.18 | **0.5444** $\pm$ **0.1147** | 44.71 | 
| **HSV (Kontrol)** | 1786.83 $\pm$ 792.26 | 16.02 $\pm$ 1.93 | 0.4170 $\pm$ 0.1053 | **6.09** | 
| **Baseline CLAHE** | 4721.66 $\pm$ 3038.35 | 12.30 $\pm$ 2.94 | 0.4767 $\pm$ 0.1592 | 8.85 | 
| **Tanpa Enhancement** | 7633.60 $\pm$ 3474.84 | 9.72 $\pm$ 1.90 | 0.1960 $\pm$ 0.1103 | \- | 

**Temuan Utama:**

* Skema berbasis HSV mengungguli CLAHE pada MSE dan PSNR (+3.72 dB pada kontrol HSV), namun CLAHE lebih unggul pada SSIM dibanding HSV tanpa filter.

* **Gaussian-HSV** mencatat MSE dan PSNR terbaik, sedangkan **Bilateral-HSV** unggul pada SSIM dengan waktu komputasi sekitar 7 kali lebih lama dan selisih PSNR yang tidak signifikan terhadap Gaussian-HSV ($p = 0.1458$).

* **Median-HSV** memberikan kompromi paling efisien antara kecepatan (6.25 ms), PSNR (16.23 dB), dan SSIM tertinggi kedua (0.5093).

## Referensi Naskah

Asyraf Pramudya Azhar, Zahrah Aliyah Zairah, Ahmad Fauzan, dan Muhammad Fadhlullah Kh.TQ, *"Restorasi Citra Digital Low-Light Menggunakan Komparasi Metode HSV, Spasial-HSV, dan Bilateral-HSV"*, Teknik Komputer, Universitas Negeri Makassar (JINTEKS, Vol. 7, No. 1, Februari 2025).