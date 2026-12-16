# Reproduksi ResNet pada CIFAR-10

Reproduksi eksperimen CIFAR-10 dari paper *Deep Residual Learning for Image Recognition* (He dkk., CVPR 2016) menggunakan PyTorch. Target utama adalah **ResNet-20** dengan test error **8,75%** (akurasi 91,25%) pada Table 6 paper.

**Hasil saat ini:** test error **8,31%** (akurasi 91,69%), atau **100,48%** dari angka paper.

**Sitasi paper:** K. He, X. Zhang, S. Ren, dan J. Sun, "Deep Residual Learning for Image Recognition," dalam *Proc. IEEE Conf. Computer Vision and Pattern Recognition (CVPR)*, 2016, hlm. 770–778, doi: [10.1109/CVPR.2016.90](https://doi.org/10.1109/CVPR.2016.90). Versi arXiv: [1512.03385](https://arxiv.org/abs/1512.03385).

**Tim:** Kelompok SKS, Deep Learning kelas RB, Institut Teknologi Sumatera

| NIM | Nama |
|---|---|
| 123140009 | Doni Agus Setiawan |
| 123140012 | Handialrizky |
| 123140212 | Diva Amalia Saputri |
| 123140078 | Najlatika |

## Ringkasan paper

Jaringan yang makin dalam ternyata bisa memiliki training error yang lebih tinggi daripada jaringan yang lebih dangkal (masalah *degradation*). Paper ini mengusulkan *residual learning*: setiap blok mempelajari sisa (residual) F(x) lalu menambahkannya ke input melalui *shortcut connection*, sehingga keluaran blok menjadi F(x) + x. Dengan cara ini jaringan yang lebih dalam tetap mudah dilatih.

Reproduksi ini berfokus pada eksperimen CIFAR-10 di Section 4.2 dan target error pada Table 6 (hlm. 7 versi arXiv).

## Dataset

CIFAR-10: 60.000 gambar berwarna 32×32 dalam 10 kelas (50.000 data latih, 10.000 data uji). Dataset diunduh otomatis oleh `torchvision` saat pelatihan, jadi tidak disimpan di repo. Sumber: [situs CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html).

## Setting reproduksi

| Pengaturan | Paper (Section 4.2) | Implementasi ini |
|---|---|---|
| Arsitektur | ResNet CIFAR, 6n+2 layer, shortcut option A | Sama; ResNet-20 = 0,27 juta parameter |
| Inisialisasi | He (Kaiming), BN setelah setiap konvolusi | Sama |
| Preprocessing | Pengurangan mean per-piksel | Sama (mean dari data latih) |
| Augmentasi | Padding 4 piksel, random crop 32×32, horizontal flip | Sama |
| Optimizer | SGD, momentum 0,9, weight decay 0,0001 | Sama |
| Batch size | 128 | 128 |
| Learning rate | 0,1; dibagi 10 pada iterasi 32.000 dan 48.000 | Sama (dihitung per iterasi) |
| Lama pelatihan | 64.000 iterasi | 64.000 iterasi (±164 epoch) |
| Perangkat | 2 GPU | 1 GPU NVIDIA T4 (Google Colab) |
| Presisi | FP32 | Mixed precision (AMP) |
| Seed | – | 42 |

## Hasil

Angka yang dilaporkan adalah test error **di akhir pelatihan** (iterasi 64.000), sama seperti paper, bukan error terbaik per epoch.

| Model | Paper error | Error kami | Akurasi kami | Capaian % |
|---|---:|---:|---:|---:|
| ResNet-20 (seed 42) | 8,75% | 8,31% | 91,69% | 100,48% |

Capaian % = akurasi kami ÷ akurasi paper × 100. Batas nilai penuh tugas besar adalah 95%.

Catatan tambahan:
- Error terbaik selama pelatihan 8,18%. Angka ini hanya sebagai informasi dan tidak dipakai sebagai hasil, karena memilih epoch berdasarkan test set sama dengan memakai test set untuk seleksi model.
- Waktu pelatihan 15,2 menit di Colab T4.
- Hasil berasal dari satu seed (42); variasi antar-run belum diukur.

![Kurva train dan test error ResNet-20](results/resnet20/curve.png)

Test error turun tajam saat learning rate diturunkan di iterasi 32.000 (dari 16,30% ke 9,99% dalam satu epoch), lalu stabil di kisaran 8,2–8,4% setelah iterasi 48.000. Pola bertangga ini sama dengan Figure 6 di paper.

File lengkap ada di [`results/resnet20/`](results/resnet20/): `log.csv` (metrik per epoch), `config.json` (konfigurasi), dan `curve.png`.

## Eksperimen tambahan

Semua run memakai setting yang sama dengan reproduksi utama (64.000 iterasi, seed 42).

| Model | Galat latih akhir | Galat uji akhir | Galat paper | Capaian % | Waktu (menit) |
|---|---:|---:|---:|---:|---:|
| ResNet-20 | 0,76% | 8,31% | 8,75% | 100,48% | 15,2 |
| **ResNet-32** | 0,22% | **7,58%** | 7,51% | 99,92% | 23,3 |
| ResNet-56 | 0,19% | 7,75% | 6,97% | 99,16% | 38,8 |
| Plain-20 | 1,23% | 9,33% | – | – | 13,9 |
| Plain-56 | 4,03% | 12,46% | – | – | 36,4 |
| ResNet-20 tanpa augmentasi | 0,00% | 15,91% | – | – | 15,0 |

| Eksperimen | Jenis | Temuan |
|---|---|---|
| **E1** Plain vs ResNet | Analisis | Plain-56 lebih buruk dari Plain-20, termasuk galat latihnya (4,03% vs 1,23%), jadi terjadi degradasi akibat sulitnya optimasi, bukan overfitting. Dengan shortcut, ResNet-56 justru lebih baik dari ResNet-20; pada 56 lapis shortcut menurunkan galat uji 4,71 poin. |
| **E2** Variasi kedalaman | Peningkatan kinerja | ResNet-32 menurunkan galat uji dari 8,31% ke 7,58%. ResNet-32 dan ResNet-56 belum dapat dibedakan dengan satu seed (setelah iterasi 48.000 galat ujinya berkisar 7,37–7,62% dan 7,49–7,88%). |
| **E3** Tanpa augmentasi | Ablasi | Galat latih turun ke 0%, tetapi galat uji naik ke 15,91% (+7,60 poin): model overfitting. |

![Plain vs ResNet](results/figures/e1_plain_vs_resnet.png)

Grafik lain: [variasi kedalaman](results/figures/e2_kedalaman.png), [dengan/tanpa augmentasi](results/figures/e3_augmentasi.png). Ringkasan semua run ada di [`results/summary.csv`](results/summary.csv), dan log tiap run di `results/<nama_run>/`. Eksperimen dijalankan dengan [`notebooks/ResNet_CIFAR10_Eksperimen_KelompokSKS.ipynb`](notebooks/ResNet_CIFAR10_Eksperimen_KelompokSKS.ipynb) (sel 11 dan 12).

## Cara menjalankan

### Notebook (cara yang dipakai untuk hasil di atas)

Hasil di tabel **Hasil** diperoleh dari notebook [`notebooks/ResNet_CIFAR10_Reproduksi_full.ipynb`](notebooks/ResNet_CIFAR10_Reproduksi_full.ipynb). Model dan hyperparameter-nya sama dengan `train.py`; bedanya, notebook menjalankan augmentasi di GPU agar pelatihan lebih cepat.

1. Buka notebook di Google Colab, lalu pilih `Runtime > Change runtime type > T4 GPU`.
2. Jalankan semua sel dengan `MODE = "uji"` (2 epoch) untuk memastikan tidak ada error.
3. Ganti ke `MODE = "penuh"` dan jalankan ulang. Log, checkpoint, dan kurva tersimpan di Google Drive. Jika sesi Colab terputus, pelatihan otomatis dilanjutkan dari checkpoint terakhir.
4. Untuk eksperimen tambahan, ubah `DEPTH`, `PLAIN`, `AUGMENT`, atau `SEED` di sel konfigurasi.

### Script `train.py` di Colab

```python
!git clone https://github.com/gusti06/resnet-cifar10-reproduction-TUBES-DL.git
%cd resnet-cifar10-reproduction-TUBES-DL
!pip install -r requirements.txt
!python train.py --depth 20 --amp --out results/resnet20
```

### Script `train.py` di komputer lokal

```bash
git clone https://github.com/gusti06/resnet-cifar10-reproduction-TUBES-DL.git
cd resnet-cifar10-reproduction-TUBES-DL
pip install -r requirements.txt
python train.py --depth 20 --out results/resnet20
```

Contoh untuk eksperimen tambahan:

```bash
python train.py --depth 20 --plain --out results/plain20        # plain network
python train.py --depth 20 --no-aug --out results/resnet20-no-aug  # tanpa augmentasi
python train.py --depth 56 --amp --out results/resnet56         # kedalaman berbeda
```

Gunakan `python train.py --help` untuk melihat semua opsi. Pelatihan otomatis melanjutkan dari `last.pt` jika file itu ada. `--amp` mengaktifkan mixed precision pada GPU CUDA.

## Perbedaan dengan paper

- **Perangkat:** satu GPU T4, sedangkan paper memakai dua GPU. Batch size tetap 128.
- **Presisi:** mixed precision (AMP) agar pelatihan lebih cepat; paper memakai FP32.
- **Augmentasi di notebook** dijalankan di GPU. Operasinya sama (padding 4, random crop, flip), hanya tempat eksekusinya yang berbeda.
- **Jumlah run:** setiap konfigurasi dijalankan satu kali (seed 42).

Perbedaan ini tidak mengubah arsitektur maupun hyperparameter. Hasil kami (8,31%) berada dalam selisih 0,44 poin dari paper.

## Struktur repo

```text
.
├── models/
│   ├── __init__.py
│   └── resnet.py              # ResNet dan plain network CIFAR (6n+2)
├── laporan/
│   └── Laporan_TubesDL_KelompokSKS_IEEE.pdf
├── Slide-DL-RB-Kelompok SKS.pdf
├── notebooks/
│   ├── ResNet_CIFAR10_Reproduksi_full.ipynb        # reproduksi ResNet-20
│   └── ResNet_CIFAR10_Eksperimen_KelompokSKS.ipynb # eksperimen E1–E3
├── results/
│   ├── README.md
│   ├── summary.csv            # ringkasan semua run
│   ├── figures/               # grafik E1–E3 dan diagram blok
│   ├── resnet20/  resnet32/  resnet56/
│   ├── plain20/  plain56/  resnet20_noaug/   # log.csv, config.json, curve.png
├── PAPER_TO_CODE.md           # pemetaan bagian paper ke kode
├── requirements.txt
└── train.py                   # script pelatihan (command line)
```

## Tautan

- Laporan (format IEEE): `laporan/Laporan_TubesDL_KelompokSKS_IEEE.pdf`
- Slide presentasi: [Slide-DL-RB-Kelompok SKS.pdf](Slide-DL-RB-Kelompok%20SKS.pdf)
- Video presentasi YouTube: https://youtu.be/5gszLrT7X6Y

## Referensi

1. K. He, X. Zhang, S. Ren, dan J. Sun, "Deep Residual Learning for Image Recognition," dalam *Proc. IEEE Conf. Computer Vision and Pattern Recognition (CVPR)*, 2016, hlm. 770–778, doi: [10.1109/CVPR.2016.90](https://doi.org/10.1109/CVPR.2016.90).
2. K. He, X. Zhang, S. Ren, dan J. Sun, "Deep Residual Learning for Image Recognition," arXiv:1512.03385, 2015. [Online]. Tersedia: https://arxiv.org/abs/1512.03385
3. A. Krizhevsky, "Learning Multiple Layers of Features from Tiny Images," Univ. of Toronto, Tech. Rep., 2009.
