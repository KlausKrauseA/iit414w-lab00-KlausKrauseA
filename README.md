# iit414w-lab00-KlausKrauseA

Lab 00 — Environment Setup · AI Workshop (IIT 414W)

---

## Prerequisites

| Requirement | Version used |
|-------------|-------------|
| [Miniconda / Anaconda](https://docs.conda.io/en/latest/miniconda.html) | any recent |
| Python | 3.12.4 |
| OS | Windows 11 (also works on macOS / Linux) |

---

## Reproduce the environment

```bash
# 1. Clone the repo
git clone https://github.com/<your-org>/iit414w-lab00-KlausKrauseA.git
cd iit414w-lab00-KlausKrauseA

# 2. Create the conda environment from the spec
conda env create -f environment.yml

# 3. Activate it
conda activate iit414w

# 4. Register the kernel with Jupyter
python -m ipykernel install --user --name iit414w --display-name "Python (iit414w)"

# 5. Launch Jupyter
jupyter notebook
```

> **FastF1 cache** — the first time you run `data_check.ipynb` FastF1 will
> download session data into `fastf1_cache/` (created automatically in the
> repo root).  That directory is listed in `.gitignore` and must **not** be
> committed.

---

## Notebooks

| Notebook | Purpose |
|----------|---------|
| `setup_check.ipynb` | Verifies Python version and all required package imports; run top-to-bottom to confirm your environment is functional. |
| `data_check.ipynb` | Downloads a live FastF1 session and queries the Jolpica (Ergast) API to confirm data access. |

---

## Repository structure

```
iit414w-lab00-KlausKrauseA/
├── README.md               ← this file (runbook)
├── environment.yml         ← conda environment spec
├── setup_check.ipynb       ← W01_Mon setup verification notebook
├── data_check.ipynb        ← FastF1 + Jolpica sanity check
├── PROMPTS.md              ← AI usage log
└── .gitignore
```

No data files are stored in the repository.  All data is downloaded at
notebook runtime.
