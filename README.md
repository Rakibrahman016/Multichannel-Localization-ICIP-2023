# A Multichannel Localization Method for Camouflaged Object Detection

Code for the IEEE ICIP 2023 paper [*A Multichannel Localization Method for Camouflaged Object Detection*](https://doi.org/10.1109/ICIP49359.2023.10222056).

The method localizes camouflaged objects in an image by combining two channels: a Class Activation Map (CAM) from an ImageNet-pretrained ResNet50, and a texture channel built from Fourier filtering and local entropy. No training on camouflage data is needed and the code runs on a CPU.

## Method

- **R1 (CAM channel):** ResNet50 (ImageNet weights) class activation map, thresholded with Otsu's method for a coarse object region.
- **R2 (texture channel):** Gaussian high-pass and low-pass filtering in the Fourier domain, then local entropy (`disk(5)` window) and Otsu thresholding for a texture-based region.
- **Fusion:** the R1 and R2 masks are combined and thresholded to give the final region of interest.

## Results

| Dataset | DSC (%) | MAE | SSIM |
|---|---:|---:|---:|
| COD10K | 83.0 | 11.88 | 0.93 |
| CHAMELEON | 73.0 | 14.69 | 0.92 |

## Setup

Requires Python 3.7+.

```bash
pip install opencv-python scikit-image tensorflow scipy numpy matplotlib pillow
```

## Usage

Put the input images (JPG/PNG) in `DataSet/` (a set of sample images is included), then run:

```bash
python ROI.py
```

Each image is resized to 224×224. Results are written to eight folders:

| Folder | Content |
|---|---|
| `GAP(R1)` | CAM heatmaps |
| `R1` | regions localized from the CAM |
| `Phase` | Fourier-filtered images |
| `Entropy` | local entropy maps |
| `R2_Mask` | binary masks from the entropy channel |
| `R2` | regions localized from the texture channel |
| `Mask(R1+R2)` | combined masks |
| `ROI` | final localized images |

Main parameters in `ROI.py`: the Fourier filter cutoff (`gaussianHP(50, …)` / `gaussianLP(50, …)`) and the entropy window (`disk(5)`).

Benchmark datasets such as COD10K and CHAMELEON must be downloaded from their official sources.

## Citation

```bibtex
@inproceedings{rahman2023multichannel,
  title     = {A Multichannel Localization Method for Camouflaged Object Detection},
  author    = {Rahman, Md. Rakibur and Chowdhury, Md. Mafri and Sarkar, Md. Shohanur Rahaman and Karim, Md. Shahriar},
  booktitle = {2023 IEEE International Conference on Image Processing (ICIP)},
  pages     = {3389--3393},
  year      = {2023},
  doi       = {10.1109/ICIP49359.2023.10222056}
}
```
