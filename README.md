# Egypt Real Estate Price Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohamedzain-data/egypt-real-estate-analysis/blob/main/real_estate_analysis.ipynb)

Analysis of 18,907 property listings in Egypt: how price per sqm changes by region, property type and size.

## Problem
Which areas and property types are the most expensive in Egypt? Is the price difference caused by the area itself, or by the type of property sold there?

## Data
- Source: [Egyptian Real Estate Listings](https://www.kaggle.com/datasets/hassankhaled21/egyptian-real-estate-listings) on Kaggle (listings from PropertyFinder Egypt).
- 19,924 raw listings, 11 columns (price, type, size, location, bedrooms, ...).
- These are **asking prices**, not final sale prices.
- The dataset is not included in this repo. Download it from the link above.

## Data Cleaning

| Step | What I did | Why | Rows left |
|------|------------|-----|-----------|
| 1 | Removed listings with no price (539) | Price is the main variable | 19,385 |
| 2 | Converted `price` from text to numbers | Text can't be used in calculations | 19,385 |
| 3 | Extracted `size_sqm` from the `size` column | The column had two units in one text field | 19,385 |
| 4 | Removed rare types (Land, Whole Building, Roof, Full Floor, Bulk Sale Unit, Bungalow) and impossible sizes (under 20 or over 5,000 sqm) | Not regular homes, or data-entry errors | 19,293 |
| 5 | Created `price_per_sqm`, removed the lowest 1% and highest 1% | Extreme values distorted the results | 18,907 |
| 6 | Split `location` into `region` and `compound` | To compare areas | 18,907 |

No exact duplicate rows or URLs were found. Near-duplicate listings (same price and size, different URL) were not checked.

## Key Findings

**1. Region matters.** For apartments, the median price per sqm in the North Coast (~68,000 EGP) is about 73% higher than in Giza (~39,000 EGP).

![Apartments by region](images/apartments_by_region.png)

**2. Property type matters too.** In the North Coast, villas (~112,000 EGP per sqm) cost about 65% more per sqm than apartments (~68,000 EGP).

![North Coast by type](images/north_coast_by_type.png)

**3. Bigger usually means more expensive**, but size alone does not decide the price. Prices spread out a lot for larger units. The chart is zoomed on listings up to 100M EGP and 1,000 sqm.

![Price vs size](images/price_vs_size.png)

## Limitations
- Asking prices may be higher than the real sale prices.
- I removed the extreme 1% on each side with a simple rule, so some real luxury listings were removed too.
- Near-duplicate listings were not checked.
- Columns like `bedrooms`, `bathrooms` and `down_payment` were not cleaned or used.
- Regions and types with very few listings were excluded from comparisons.

## How to run
1. Download the dataset from Kaggle and put it in the project folder.
2. Open `real_estate_analysis.ipynb` in Google Colab (use the badge at the top) or Jupyter.
3. Run all the cells.

## Tools
Python, pandas, matplotlib, Google Colab.

## Author
**Mohamed Zain**
[LinkedIn](https://www.linkedin.com/in/mohamed-zain-a3475b353/) | [GitHub](https://github.com/mohamedzain-data)
