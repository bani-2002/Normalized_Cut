# Normalized Cut Image Segmentation

This project explores image segmentation using the Normalized Cut (Ncut) spectral clustering method. The notebooks build a sparse pixel-affinity graph, compute eigenvectors of its normalized Laplacian, and cluster the resulting spectral embedding to produce segmentation maps.

The project includes a brain MRI example and a sample notebook with five brain images. It is an educational project and is not intended for medical diagnosis.

## Repository contents

| Path                              | Description                                                                                                    |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `test/Ncut.ipynb`               | Ncut segmentation on the included TCGA lower-grade glioma image slices, with comparison to the provided masks. |
| `test/input/`                   | Included MRI slices and manual segmentation masks.                                                             |
| `test/output/`                  | Example output images from the Ncut notebook.                                                                  |
| `sample test/sample_test.ipynb` | Ncut example using five sample brain images.                                                                   |
| `sample test/input/`            | Sample input images.                                                                                           |
| `sample test/output/`           | Example segmentation results.                                                                                  |
| `requirements.txt`              | Python package dependencies.                                                                                   |
| `docs/`                         | Background papers on graph cuts and Normalized Cut.                                                            |

## Setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/bani-2002/Normalized_Cut.git
cd Normalized_Cut
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows PowerShell, create and activate the environment with:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

The notebooks require Jupyter if you are not running them through an editor such as VS Code. Install it into the active environment with:

```bash
python -m pip install notebook
```

## Run the notebooks

The notebooks use paths relative to their own folders. From the repository root, start each notebook with its folder as the working directory:

```bash
cd test
jupyter notebook Ncut.ipynb
```

Or, in a separate terminal with the environment activated:

```bash
cd "sample test"
jupyter notebook sample_test.ipynb
```

Run the notebook cells in order. The Ncut notebook uses images and masks under `test/input/` and writes results under `test/output/`. The sample notebook uses images under `sample test/input/` and writes results under `sample test/output/`.

## Dataset

The `test/input/` images are a subset of the LGG MRI segmentation dataset, which contains brain MR images and manual FLAIR abnormality masks. The original dataset is available on [Kaggle](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation). The repository's `test/input/README.md` describes the dataset and image format.
