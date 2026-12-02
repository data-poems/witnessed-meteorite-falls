---
task_categories:
  - feature-extraction
language:
  - en
tags:
  - meteorites
  - nasa
  - astronomy
  - space
  - geospatial
  - earth-science
  - observed-events
  - planetary-science
pretty_name: Witnessed Meteorite Falls - NASA Catalog
size_categories:
  - 1K<n<10K
---

# Witnessed Meteorite Falls - NASA Catalog

1,097 meteorites observed falling to Earth (1688-2013)

NASA meteorite catalog filtered to witnessed falls only. The file contains classifications, fall years, and locations, with the missing values described below. It contains no trajectories or measurements of sample condition.

## Dataset Structure

See `demo_notebook.ipynb` for data exploration examples.

- The local data file is `witnessed_meteorite_falls.json` and contains 1,097 records.
- `date` stores a year as January 1, not an exact fall date. Nineteen records have no year.
- `mass_g` and `country` are null in every record, so the notebook skips mass statistics and rankings.
- Mason Gully has both `latitude` and `longitude` set to `0` as a missing-location placeholder; exclude that pair from geographic analysis.

## Usage

The hosted loading example requires the `datasets` Python package and network access. The local loading example uses only Python's standard library. Run local examples from the repository root.

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("lukeslp/witnessed-meteorite-falls")
```

Or load the local file:

```python
import json
with open('witnessed_meteorite_falls.json') as f:
    data = json.load(f)
```

To explore the notebook, open `demo_notebook.ipynb` in Jupyter with a Python 3 kernel and `pandas`, `matplotlib`, and `numpy` available.

## Citation

```bibtex
@dataset{witnessed_meteorite_falls_2026,
  title = {Witnessed Meteorite Falls - NASA Catalog},
  author = {Steuber, Luke},
  year = {2026},
  url = {https://huggingface.co/datasets/lukeslp/witnessed-meteorite-falls}
}
```


## Distribution

- **GitHub**: [data-poems/witnessed-meteorite-falls](https://github.com/data-poems/witnessed-meteorite-falls)

## License

I dedicate my rights in this compilation under CC0 1.0. The data comes from the third-party Meteoritical Bulletin through NASA; upstream redistribution terms have not been verified. The dataset is not cleared for redistribution until applicable upstream terms or permission are documented. The card omits a dataset-wide license declaration while those rights remain unresolved. See [LICENSE.md](LICENSE.md).
