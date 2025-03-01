# MFNeRF: Memory Efficient NeRF with Mixed-Feature Hash Table
Yongjae Lee, Li Yang, Deliang Fan<br>
| [arXiv](https://arxiv.org/abs/2304.12587) | [paper](https://ieeexplore.ieee.org/abstract/document/10943289) | [video](https://www.youtube.com/watch?v=v9dUmQ5aykk) |<br>
![Teaser image](assets/teaser.png)

## Overview
This repository provides the official implementation of MFNeRF. The Mixed-feature hash encoding is implemented in cuda code within the tiny-cuda-nn framework. 

> Abstract: *Recently, neural radiance fields (NeRFs) have shown re-markable performance in generating photorealistic novel views in 3D modeling. The traditional NeRF typically requires extensive training and long rendering times, inspiring many recent works to utilize efficient data structures, such as feature grids, to ease the computational burden of multilayer perceptron networks. However, Those approaches require storing features in dense grids that de-mands a substantial amount of memory space, resulting in a notable memory bottleneck. Consequently, it leads to a significant increase in training time. To address this is-sue, in this work, we propose MFNeRF, a memory-efficient NeRF framework that employs a mixed-feature hash table to improve memory efficiency and reduce training time while maintaining reconstruction quality. Specifically, we first de-sign a mixed-feature hash encoding method to adaptively mix parts of multi-leve I feature grids and map them to a single hash table. Following that, in order to obtain the correct index of a grid point, we further develop an index transformation method that transforms indices of an arbitrary-level grid to those of a canonical grid. Extensive benchmarking against the state-of-the-art methods, including Instant-NGp, TensoRF, and DVGO, indicates that our MFNeRF achieves faster training and rendering times on the same GPU hardware, with a significantly smaller memory, while maintaining similar or even higher reconstruction quality. Compared to the InstantNGP-Big model, our method could achieve 89% improvement in the figure of merit, defined in terms of PSNR*FPS/MB.*

## Quick start

This code repository is based on [ngp_pl](https://github.com/kwea123/ngp_pl), a pytorch implementation of [instant-ngp](https://github.com/NVlabs/instant-ngp). We modified [tiny-cuda-nn framework](https://github.com/NVlabs/tiny-cuda-nn@6f018a9) to implement the Mixed-feature hash encoding.

### Dataset
See the following links to download the datasets.
- [Synthetic_NeRF, Synthetic_NSVF, BlendedMVS, TanksAndTemples](https://github.com/facebookresearch/NSVF#dataset)
- [NeRF++](https://github.com/Kai-46/nerfplusplus#data)
- [MipNeRF360](https://jonbarron.info/mipnerf360/)

### Installation & Run

1. Clone this repo and enter the project root directory.
```shell
git clone https://github.com/ASU-ESIC-FAN-Lab/MFNeRF.git
cd MFNeRF
```

2. Set up the conda environment.
```shell
conda env create -f environment.yml
conda activate MFNeRF
```

3. Install python packages.
```shell
export CUDA_HOME=$CONDA_PREFIX
# Install torch-scatter: https://github.com/rusty1s/pytorch_scatter#installation
pip install --no-build-isolation torch-scatter -f https://data.pyg.org/whl/torch-1.13.1+cu116.html
# Install tiny-cuda-nn. Set TCNN_CUDA_ARCHITECTURES=86 if your gpu is newer than Ampere architecture.
TCNN_CUDA_ARCHITECTURES=86 pip install --no-build-isolation submodules/tiny-cuda-nn/bindings/torch
# Install apex for FusedAdam: https://github.com/NVIDIA/apex#linux
pip install -v --disable-pip-version-check --no-cache-dir --no-build-isolation --config-settings "--build-option=--cpp_ext" --config-settings "--build-option=--cuda_ext" --config-settings "--build-option=--deprecated_fused_adam" git+https://github.com/NVIDIA/apex@0da3ffb
# Install cuda extension of this model.
pip install --no-build-isolation models/csrc
# Install core packages.
pip isntall -r requirements.txt
```

4. Train and evaluate the model for the lego scene in Synthetic_NeRF dataset. 
```shell
python train.py --root_dir <path/to/lego> --exp_name lego --num_epochs 20 --batch_size 16384 --lr 2e-2 --eval_lpips --L 16 --F 2 --T 20 --N_min 16 --grid MixedFeature --N_tables 8 --rgb_channels 128 --rgb_layers 2
```
For benchmarking,
```shell
# Synthetic_NeRF
bash ./benchmarking/benchmark_synthetic_nerf_hash.sh  # Instant-NGP
bash ./benchmarking/benchmark_synthetic_nerf_mf.sh    # MFNeRF
# MipNeRF360
bash ./benchmarking/benchmark_mipnerf360_hash.sh      # Instant-NGP
bash ./benchmarking/benchmark_mipnerf360_mf.sh        # MFNeRF
```

## Acknowledgments
We thank the authors of [ngp_pl](https://github.com/kwea123/ngp_pl) and [instant-ngp](https://github.com/NVlabs/instant-ngp) for making their implementations available, which greatly facilitated our implementation of MFNeRF.

<section class="section" id="BibTeX">
  <div class="container is-max-desktop content">
    <h2 class="title">BibTeX</h2>
    If you find this repository helpful, please cite this paper. </br>
    <pre><code>@INPROCEEDINGS{10943289,
    author={Lee, Yongjae and Yang, Li and Fan, Deliang},
    booktitle={2025 IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)}, 
    title={MFNeRF: Memory Efficient NeRF with Mixed-Feature Hash Table}, 
    year={2025},
    volume={},
    number={},
    pages={2686-2695},
    doi={10.1109/WACV61041.2025.00266}
}</code></pre>
  </div>
</section>