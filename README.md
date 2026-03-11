# iit414w-lab00-KlausKrauseA

Lab 0 — Artificial Intelligence Workshop (IIT 414W)

## Purpose

This repository contains the environment setup and sanity-check notebooks for Lab 0. It demonstrates a reproducible conda environment for Formula 1 data analysis using FastF1 and the Jolpica-F1 API.

## Reproducing the Environment

### Prerequisites

- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Anaconda](https://www.anaconda.com/products/distribution) installed
- Git

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/KlausKrauseA/iit414w-lab00-KlausKrauseA.git
   cd iit414w-lab00-KlausKrauseA
   ```

2. **Create the conda environment**

   ```bash
   conda env create -f environment.yml
   ```

3. **Activate the environment**

   ```bash
   conda activate iit414w-lab00
   ```

4. **Launch JupyterLab**

   ```bash
   jupyter lab
   ```

5. **Run the notebooks in order**

   - Open `setup_check.ipynb` and run all cells top-to-bottom (Kernel → Restart & Run All)
   - Open `data_check.ipynb` and run all cells top-to-bottom (Kernel → Restart & Run All)

### Notes

- The FastF1 cache is stored locally in `./cache/` (ignored by `.gitignore`). The first run will download data; subsequent runs will use the cache and be faster.
- No data files are committed to this repository. All data is downloaded at runtime.
- Tested on macOS 14 (Apple Silicon) and Ubuntu 22.04 with Python 3.11.
