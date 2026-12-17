# Project Scope — DIS-3.3 Data Integration

## Overview
Collect worldwide box office data from Box Office Mojo (including IMDb `tt...` IDs from release/detail pages) and integrate it with IMDb TSV datasets and additional metadata for analysis.

## Repository Structure
```text
DIS-3.3-Data-Integration/
├── data/               # Local / gitignored (raw backups in ~/dis/sicherung)
│   ├── raw/
│   └── processed/
├── datasets/
│   ├──IMDB/
│   ├──TMDB/
│   ├── rating/
│   └── datasets.md
├── docs/
|   ├── images
|   |   └── banner.jpg
│   ├── git-log.md
│   ├── project-scope.md
│   └── scraping.md
├── src/
│   ├── add_imdb_ratings.ipynb
│   ├── add_original_language.ipynb
│   ├── box_office_scraper.ipynb
│   └── mojo_table_size.ipynb
├── .gitignore
├── AI_USAGE.md
├── LICENSE
├── README.md
├── ideas.md
└── world-cafe.md
```
