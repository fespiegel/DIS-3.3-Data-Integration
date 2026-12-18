# World Café · Team <name> · 18.12.26

## Who sat where
| Member | Round 1 | Round 2 | Round 3 |
|--------|---------|---------|---------|
| [fespiegel](https://github.com/fespiegel) | B | C | D |
| [marlonasah](https://github.com/marlonasah) | - | - | - |
| [1sra4](https://github.com/1sra4) | - | - | - |
| [Saichiiro2133](https://github.com/Saichiiro2133) | D | E | A |

## Table A · Sources and licences
- Current state: Licenses and sources for publishable datasets have been added. Attribution for both IMDB and TMDB data has been added to the datasets directory. A Disclaimer for non-publishable data has also been added.
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table B · Web scraping
- Current state: We scraped worldwide box office data and IMDb IDs via Box Office Mojo, and enriched the dataset by scraping additional metadata (e.g. original language) from TMDB. All Python scraping scripts are stored in `src/`, resulting in 1,350 collected films (2000–2026).
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table C · Cleaning and Validation
- Current state:  We inspected `dataset_final.csv` (1,350 rows, 0 duplicates) and identified key raw-data quirks: currency and percentage strings (`$`, `,`, `%`, `<0.1%`), 76 `'-'` entries in `domestic`/`domestic_pct` (no US release), and 2 missing `imdb_rating`/`imdb_votes` values (both 2026 releases). Automated validation checks and saving a cleaned version (`data/processed/`) are still being finalized. Additionally, `tmdb_status == "ok"` holds across all 1,350 rows, confirming no failed TMDB lookups had to be filtered out during validation.
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table D · Integration
- Current state: We combined (1) Box Office Mojo worldwide yearly charts (web scraping), (2) TMDB (API) and (3) the IMDb Non-Commercial Datasets (`title.ratings.tsv`, official download). All three are joined on the **IMDb ID** (`tt…`), a code, never on film titles.
Box Office Mojo links every film's detail page to its IMDb page. Our scraper (`src/box_office_scraper.ipynb`) reads the top 50 films per year (2000–2026), opens each detail page and extracts the `tt…` ID from that link.
- Feedback we got: *(Add after café)*
- Ideas from other teams: *(Add after café)*

## Table E · the Dataset
- Current state: `dataset_final.csv` (1,350 rows, 16 columns, 2000–2026) is assembled locally under `data/raw/` (not published in Git due to source terms/licences), while the data dictionary and scope/limits documentation are being completed.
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
