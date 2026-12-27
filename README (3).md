# DIP Image Compression Benchmark

### Rate-Distortion Benchmarking Suite: Classical vs. Learned Image Codecs

**Course:** CSE 681 Digital Image Processing & Video Processing  
**Project:** 30  
**Team:** 3 students  
**Duration:** 9 weeks  
**Status:** Milestone 3 (final): experiments and final report completed

## Overview

This project develops a **reproducible benchmarking pipeline** for comparing traditional image compression formats with pretrained neural image compression models. The goal is to understand the trade-offs between **compressed bitrate, reconstructed image quality, and computational cost** under one consistent evaluation protocol.

The benchmark uses shared lossless test images, multiple operating points per codec, standard image-quality metrics, and documented software and hardware settings. The project focuses on **fair comparison and reproducibility**, not on training a new compression model.

## Compression Methods

| Category | Codecs / models | Quality levels |
|---|---|---|
| Classical | JPEG, WebP, AVIF | 10, 20, 30, 40, 50, 60, 70, 80, 90, 95 |
| Classical | JPEG 2000 | compression rates 100, 80, 60, 40, 30, 20, 15, 10, 5, 2 |
| Learned | Factorized Prior (`bmshj2018_factorized`) | 1 to 8 |
| Learned | Scale Hyperprior (`bmshj2018_hyperprior`) | 1 to 8 |
| Learned | Cheng2020 Anchor (`cheng2020_anchor`) | 1 to 6 |

Learned models are loaded as pretrained MSE-optimized checkpoints from [CompressAI](https://github.com/InterDigitalInc/CompressAI) 1.2.8.

## Datasets

| Dataset | Images used | Source | License |
|---|---|---|---|
| Kodak | all 24 images, 768x512 | [r0k.us/graphics/kodak](https://r0k.us/graphics/kodak/) | no formal license; released by Kodak for unrestricted usage |
| Tecnick (TESTIMAGES) | 100 RGB images, 1200x1200 (selected from 900 files) | [TESTIMAGES on SourceForge](https://sourceforge.net/projects/testimages/files/OLD/OLD_SAMPLING/) | CC BY-NC-SA 4.0 |
| CLIC 2025 validation | all 32 images | [CLIC 2025 tasks](https://archive.compression.cc/2025/tasks/) | Unsplash license |

Images are not committed to this repository. The notebooks download them, check every file, and record dimensions, format, colour mode, file size and SHA-256 checksums in `reports/`.

## Evaluation Metrics

- **Bits per pixel (bpp):** `(compressed_bytes x 8) / (width x height)`, using the original image size.
- **PSNR:** pixel-wise reconstruction fidelity in dB; higher is better.
- **SSIM:** structural similarity; higher is better.
- **MS-SSIM:** structural similarity across multiple scales; higher is better.
- **LPIPS and DISTS:** learned perceptual distances; lower is better. Computed on the first two images of each dataset, on central crops of up to 512x512 pixels.
- **Encoding and decoding time:** measured on Colab CPUs. The CPU models differ between runs, so times are indicative.

## Evaluation Protocol

1. **Same inputs:** every codec receives the same lossless 8-bit RGB image, and every reconstruction keeps the original size.
2. **Padding:** for learned codecs, images are zero-padded symmetrically to a multiple of 64 and cropped back after decoding.
3. **Rate:** bpp is computed from the real compressed file or entropy-coded bitstream, not from estimated likelihoods. For learned codecs, a 4-byte allowance for the latent shape is added to the payload. **Exception:** Cheng2020 Anchor on Tecnick and CLIC uses likelihood-estimated rates, because its real entropy coding on the CPU is too slow for these datasets. These results are marked as estimated and were checked against real coding on one image per dataset (bitrate differences of up to 1.6% on Tecnick and 20.2% on CLIC).
4. **Distortion:** learned-codec outputs are rounded to 8-bit values before evaluation, and the same metric function is used for all codecs.
5. **Averaging:** metrics are computed per image and averaged over each dataset for every codec and quality level.
6. **BD-rate:** computed against JPEG, only over the overlapping quality range. The cross-codec comparison uses a cubic fit on operating points up to 2 bpp; the classical notebook uses PCHIP interpolation over the full range, so the two sets of values are not interchangeable.
7. **Timing:** codecs are timed on the CPU and medians are reported. A GPU is used only for the quality metrics and for running some of the learned models.
8. **Reproducibility:** fixed random seed (42), pinned package versions, recorded encoder settings.

## Main Results (Milestone 3)

The benchmark covers seven codecs on 156 images (24 Kodak, 100 Tecnick, 32 CLIC), with 6,240 classical and 3,432 learned configurations.

PSNR-based BD-rate (%) against JPEG. Negative values mean fewer bits at the same quality:

| Codec | Kodak | Tecnick | CLIC |
|---|---:|---:|---:|
| JPEG2000 | -45.7 | -50.5 | -58.3 |
| WebP | -35.6 | -36.6 | -34.4 |
| AVIF | -53.2 | -55.9 | -58.1 |
| Factorized Prior | -46.1 | -48.1 | -44.5 |
| Scale Hyperprior | -56.0 | -58.9 | -57.6 |
| Cheng2020-Anchor | -65.5 | -69.6\* | -71.0\* |

\* Likelihood-estimated bitrate, not real entropy coding.

![PSNR rate-distortion curves of all codecs](results/M3_comparison/rd_psnr.png)

- **No codec is best everywhere.** With real coding, the largest savings are from Cheng2020 Anchor on Kodak, Scale Hyperprior on Tecnick and JPEG 2000 on CLIC, where AVIF is only 0.2 percentage points behind.
- **AVIF** gives the lowest DISTS at 0.5 bpp among the codecs with a value at that rate, on all three datasets (subset of two images per dataset).
- **JPEG** is the fastest codec, while Cheng2020 Anchor takes about 54 s to encode and 116 s to decode a CLIC image on the CPU (median).

All tables and figures are in [`results/M3_comparison/`](results/M3_comparison/).

## Repository Layout

```text
DIP-Image-Compression-Benchmark/
├── notebooks/
│   ├── Dataset_Preparation_kodak.ipynb                  (M1, Kodak download and checks)
│   ├── Dataset_Preparation_milestone1.ipynb             (M1, Kodak, Tecnick and CLIC preparation)
│   ├── AI_Compression_try.ipynb                         (M1, first test of the learned codecs)
│   ├── Evaluation_try.ipynb                             (M1, first metrics and JPEG test)
│   ├── AI_Compression_&__Evaluation_milestone_1.ipynb   (M1, model loading, preprocessing, metrics)
│   ├── M2_StudentA_Classical codec.ipynb                (M2, classical codecs on Kodak)
│   ├── M2_StudentB_Learned_Codecs.ipynb                 (M2, learned codecs on Kodak)
│   ├── M2_StudentC_Comparison.ipynb                     (M2, comparison on Kodak)
│   ├── Student_A_Milestone3_4_samples.ipynb             (M3, earlier CPU version of the classical benchmark)
│   ├── Student_A_Milestone3_CPU_GPU.ipynb               (M3, classical codecs on all datasets)
│   ├── M3_StudentB_Learned_Codecs.ipynb                 (M3, learned codecs on all datasets, ablations)
│   └── M3_StudentC_Comparison.ipynb                     (M3, final comparison of all seven codecs)
├── references/
│   └── references.bib
├── reports/                     (dataset checks and environment files)
├── results/
│   ├── AI_compression/          (M1 single-image test)
│   ├── evaluation/              (M1 JPEG and metric tests)
│   ├── M2_classical_results/    (M2 classical results on Kodak)
│   ├── M2_learned/              (M2 learned results on Kodak)
│   ├── M2_comparison/           (M2 comparison on Kodak)
│   ├── M3_classical/            (M3 classical results, 6,240 configurations)
│   ├── M3_learned/              (M3 learned results, 3,432 configurations, ablations and CPU timing)
│   └── M3_comparison/           (M3 RD curves, BD-rate, perceptual, timing and visual comparison)
├── .gitignore
├── README.md
├── README_Milestone_1.md
└── requirements.txt
```

## Getting Started (Google Colab)

1. Put the datasets in Google Drive under `MyDrive/DIP_Project/datasets/`, in the folders `kodak`, `tecnick` and `clic_validation`. The classical notebook also needs the Milestone 1 manifest at `DIP_Project/reports/dataset_information.csv`.
2. Run the three Milestone 3 notebooks in this order:

| Order | Notebook | Runtime | Output folder in `DIP_Project` |
|---:|---|---|---|
| 1 | `Student_A_Milestone3_CPU_GPU.ipynb` | GPU | `Milestone_3/runs/classical_tecnick100_gpu_v5` |
| 2 | `M3_StudentB_Learned_Codecs.ipynb` | GPU recommended | `M3_learned` |
| 3 | `M3_StudentC_Comparison.ipynb` | CPU or GPU | `M3_comparison` |

3. In each notebook, run the installation cell, restart the session (Runtime, Restart session), then run the remaining cells.
4. Before the comparison notebook, copy `classical_full_results.csv` to `DIP_Project/M3_classical/`. If it is missing, the notebook reads the copy in this repository.

Main dependencies:

```python
%pip install "compressai==1.2.8" pytorch-msssim
%pip install "Pillow>=11.3" numpy pandas scipy matplotlib
%pip install lpips DISTS-pytorch
```

**Note:** CompressAI 1.2.8 asks for NumPy older than 2.0, which is not available for Python 3.13 on Colab. The installation cell of `M3_StudentB_Learned_Codecs.ipynb` handles this case. The package versions of the learned run are in [`requirements_m3.txt`](results/M3_learned/requirements_m3.txt). Colab files are temporary, so results are saved to Google Drive.

## Development Roadmap

| Milestone | Due | Weight | Scope |
|---|---|---:|---|
| M1 Proposal and literature review | Week 3 | 15% | Dataset preparation, environment setup, model loading, preprocessing, evaluation functions, protocol |
| M2 Implementation and preliminary results | Week 6 | 35% | Classical and learned codecs on Kodak at all quality levels, check against published CompressAI results, first comparison table |
| M3 Final report and presentation | Week 9 | 50% | All datasets, RD curves, BD-rate, timing, ablations, final report, repository and demo |

### Current status

- **Milestone 1 (done):** dataset preparation and validation with SHA-256 checksums, environment setup, model loading, preprocessing and metric functions, single-image feasibility test.
- **Milestone 2 (done):** classical and learned codecs on all 24 Kodak images, check of the learned codecs against the results published by CompressAI, and a first comparison.
- **Milestone 3 (done):** all seven codecs on Kodak, Tecnick and CLIC, with RD curves, BD-rate, perceptual metrics, timing, visual comparison, ablations and the final report.

## Team

| Member | Role | Responsibility |
|---|---|---|
| Elham Ehab | Student A in M1, Student B in M2 and M3 | Datasets and literature review (M1); learned codecs on Kodak (M2); learned codec benchmark on Kodak, Tecnick and CLIC, ablations and CPU timing (M3) |
| Roqaia Khalid | Student B in M1, Student A in M2 and M3 | CompressAI setup and first tests (M1); classical codecs and Tecnick subset (M2); classical codec benchmark on Kodak, Tecnick and CLIC, BD-Rate, BD-PSNR and complexity (M3) |
| Shimaa Sherif | Student C | Evaluation metrics, protocol and codec comparisons (M1, M2); cross-codec comparison and perceptual-metric notebook and results (M3) |

## References

The full bibliography is in [`references/references.bib`](references/references.bib). Main references:

1. Ballé, Laparra and Simoncelli, [End-to-End Optimized Image Compression](https://arxiv.org/abs/1611.01704), ICLR 2017
2. Ballé et al., [Variational Image Compression with a Scale Hyperprior](https://arxiv.org/abs/1802.01436), ICLR 2018
3. Minnen, Ballé and Toderici, [Joint Autoregressive and Hierarchical Priors for Learned Image Compression](https://arxiv.org/abs/1809.02736), NeurIPS 2018
4. Cheng et al., [Learned Image Compression with Discretized Gaussian Mixture Likelihoods and Attention Modules](https://arxiv.org/abs/2001.01568), CVPR 2020
5. Bégaint et al., [CompressAI](https://github.com/InterDigitalInc/CompressAI), 2020
6. Tatwawadi et al., [What Matters in Practical Learned Image Compression](https://arxiv.org/abs/2605.05148), CVPR 2026
7. [CLIC 2025 Challenge on Learned Image Compression](https://archive.compression.cc/2025/tasks/)

---

*Academic project for the CSE 681 Digital Image Processing course.*
