# Box Office Mojo Scraper

Local prototype in `src/box_office_test.ipynb` for testing retrieval of worldwide box office data from Box Office Mojo (2026).

TMDB original language scraper `add_original_language.ipynb` to scrape the original language of each movie as well as their respective ISO codes for further analysis.

## Raw Data Handling
- Scraped raw data (such as `data/raw/mojo_world_2026.csv`) is **not** published on GitHub and is excluded via `.gitignore`.
- We share the raw data files separately via a shared cloud folder with the team.
- We added the relevant ratings data from the IMDB Ratings Dataset `title.ratings.tsv` to our final dataset via `add_imdb_ratings.ipynb`
