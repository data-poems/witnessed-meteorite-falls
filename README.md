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
dataset_info:
  features:
    - name: latitude
      dtype: float64
    - name: longitude
      dtype: float64
    - name: name
      dtype: string
    - name: description
      dtype: string
    - name: category
      dtype: string
    - name: date
      dtype: string
    - name: country
      dtype: string
    - name: mass_g
      dtype: float64
    - name: meteorite_class
      dtype: string
    - name: fall_type
      dtype: string
  splits:
    - name: train
      num_examples: 1097
---

# Witnessed Meteorite Falls - NASA Catalog

1,097 meteorites observed falling to Earth from 1688 to 2013.

## What's Inside

- 1,097 witnessed falls (not discovered finds)
- 325 years of documented observations
- Fall years and locations, with the missing values described below
- Petrologic classifications

## Witnessed vs Found

Most meteorites are "finds", discovered long after they landed. Witnessed falls make up about 3% of the catalog. This file records fall years, not exact dates, and contains no trajectories or measurements of sample condition.

## Filtering Criteria

- Fall type: "Fell" only
- Excludes: "Found" meteorites
- Reduces NASA catalog by 97.1%

## Date Range

| Metric | Value |
|--------|-------|
| Earliest | 1688 |
| Latest | 2013 |
| Span | 325 years |

## Record Structure

```json
{
  "latitude": -36.61667,
  "longitude": 145.2,
  "name": "Murchison",
  "description": "Meteorite Murchison - CM2. Mass: Unknown. Found: Fell.",
  "category": "witnessed_meteorite_falls",
  "date": "1969-01-01",
  "country": null,
  "mass_g": null,
  "meteorite_class": "CM2",
  "fall_type": "Fell"
}
```

- This file holds a year, not a day. `date` is that year written as January 1, and 19 records have no year.
- `mass_g` and `country` are empty in every record. For masses, use the [large meteorites dataset](https://huggingface.co/datasets/lukeslp/large-meteorites), which keeps them for specimens of 1 kg and up.
- Mason Gully has both `latitude` and `longitude` set to `0` as a missing-location placeholder. Exclude that pair from geographic analysis.

## Notable Witnessed Falls

- Murchison (1969): Australia, CM2 carbonaceous chondrite, amino acids discovered
- Allende (1969): Mexico, CV3, oldest material in the solar system
- Peekskill (1992): New York, caught on video hitting a car
- Chelyabinsk (2013): Russia, largest airburst since Tunguska

## Usage

Run the Python example below from the repository root with Python 3 and `pandas` available.

For the full exploration, open `demo_notebook.ipynb` in Jupyter with a Python 3 kernel. Its imports require `pandas`, `matplotlib`, and `numpy`. Mass statistics and rankings are skipped because all masses are null; temporal plots omit missing years, and the map omits the `(0, 0)` placeholder.

```python
import json
import pandas as pd

with open('witnessed_meteorite_falls.json') as f:
    falls = json.load(f)

df = pd.DataFrame(falls)
print(f"Total witnessed falls: {len(df):,}")

# Find carbonaceous chondrites (rare, organic-rich)
carbonaceous = df[df['meteorite_class'].str.startswith('C', na=False)]

# Falls by century
df['century'] = (pd.to_datetime(df['date'], errors='coerce').dt.year // 100) * 100
by_century = df.groupby('century').size()
```

## Source & License

Data from the Meteoritical Bulletin by way of NASA's Open Data Portal. The portal page it came from (data.nasa.gov/dataset/meteorite-landings) is no longer online.

I dedicate my rights in this compilation under CC0 1.0. That dedication does not establish redistribution rights for the third-party source data; its upstream terms have not been verified. The dataset is not cleared for redistribution until applicable upstream terms or permission are documented. The card and metadata omit a dataset-wide license declaration while those rights remain unresolved. See [LICENSE.md](LICENSE.md).

## Distribution

- **HuggingFace**: [lukeslp/witnessed-meteorite-falls](https://huggingface.co/datasets/lukeslp/witnessed-meteorite-falls)
- **GitHub Gist**: [Demo Notebook](https://gist.github.com/lukeslp/795a4f4b59954b3f30f3b80a7c77a481)

## Structured Data (JSON-LD)

```json
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "Witnessed Meteorite Falls - NASA Catalog",
  "description": "1,097 witnessed meteorite falls with classifications and recorded years from 1688 to 2013. Dates have year-only precision; 19 years are missing. Mass and country are null throughout, and one location uses a (0, 0) placeholder.",
  "url": "https://huggingface.co/datasets/lukeslp/witnessed-meteorite-falls",
  "conditionsOfAccess": "Source data redistribution rights are unresolved. CC0 applies only to the compiler's own rights; see LICENSE.md.",
  "creator": {
    "@type": "Person",
    "name": "Luke Steuber",
    "url": "https://lukesteuber.com"
  },
  "keywords": ["meteorites", "NASA", "astronomy", "witnessed falls", "planetary science", "geospatial"],
  "temporalCoverage": "1688/2013",
  "spatialCoverage": {
    "@type": "Place",
    "name": "Global"
  },
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "application/json",
      "contentUrl": "https://huggingface.co/datasets/lukeslp/witnessed-meteorite-falls"
    }
  ]
}
```
