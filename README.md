# NI-PDD – Data Preprocessing

Homework for the course [NI-PDD](https://courses.fit.cvut.cz/NI-PDD/) at FIT CTU.

## Structure

| Folder | Content |
|---|---|
| `HW01/` | Homework 1 – data validation & cleaning of The Met Open Access dataset |
| `environment.yml` | conda environment used for all homework |

## Environment

```bash
conda env create -f environment.yml        # first time
conda env update -f environment.yml --prune  # after a change of environment.yml
conda activate pdd
python -m ipykernel install --user --name pdd --display-name "Python 3.12 (pdd)"
```

Then select the kernel **Python 3.12 (pdd)** in Jupyter / VS Code.

## Data

Datasets are not part of the repository (`*.csv` is in `.gitignore`, the files exceed GitHub's 100 MB limit).

**HW01:** download `MetObjects.csv` from <https://github.com/metmuseum/openaccess/> and save it into `HW01/`.
The notebook currently reads `HW01/MetObjects_bigger.csv` (the version downloaded on 4. 11. 2026, 503 073 rows).
