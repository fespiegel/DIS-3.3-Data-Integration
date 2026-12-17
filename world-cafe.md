# World Café · Team <name> · 18.12.26

## Who sat where
| Member | Round 1 | Round 2 | Round 3 |
|--------|---------|---------|---------|
| [fespiegel](https://github.com/fespiegel) | - | - | - |
| [marlonasah](https://github.com/marlonasah) | - | - | - |
| [1sra4](https://github.com/1sra4) | - | - | - |
| [Saichiiro2133](https://github.com/Saichiiro2133) | - | - | - |

## Table A · Sources and licences
- Current state: Licenses and sources for publishable datasets have been added. Attribution for both IMDB and TMDB data has been added to the datasets directory. A Disclaimer for non-publishable data has also been added.
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table B · Web scraping
- Current state: We scraped worldwide box office data and IMDb IDs via Box Office Mojo, and enriched the dataset by scraping additional metadata (e.g. original language) from TMDB. All Python scraping scripts are stored in `src/`, resulting in 1,350 collected films (2000–2026).
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table C · Cleaning and Validation
- Current state: We inspected `dataset_final.csv` (1,350 rows, 0 duplicates) and identified key raw-data quirks: currency and percentage strings (`$`, `,`, `%`, `<0.1%`), 76 `'-'` entries in `domestic`/`domestic_pct` (no US release), and 2 missing `imdb_rating`/`imdb_votes` values (both 2026 releases). Numeric parsing logic (`NaN` instead of `0` for `'-'`) is drafted in Python, while automated validation checks and saving a cleaned version (`data/processed/`) are still being finalized.
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table D · Integration
- Current state:
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table E · the Dataset
- Current state:
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Harvest
- Patterns: *(Add after café)*
- Solutions: *(Add after café)*
- Open questions: *(Add after café)*

## Next steps
- [ ] Sources and licences
  - [ ] ...
- [ ] Web scraping
  - [ ] ...
- [ ] Cleaning and Validation
  - [ ] ...
- [ ] Integration
  - [ ] ... 
- [ ] the Dataset
  - [ ] ...
