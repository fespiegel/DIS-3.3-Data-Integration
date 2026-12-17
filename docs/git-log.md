# Git History, Setup & Actions Log

This guide documents how to set up the same local environment, understand Git/ignore behavior, and work on `DIS-3.3-Data-Integration` (`main`).

## 1. Environment & Package Setup
Creates the project folders and an isolated Python virtual environment (`.venv`) so everyone uses the same packages without polluting global Python:

````bash
mkdir -p data/raw data/processed
~/anaconda3/python.exe -m venv .venv        # Explicit Anaconda path avoids Windows Store aliases
source .venv/Scripts/activate              # Activates .venv in Git Bash
python --version                           # Confirms active Python interpreter
pip install requests beautifulsoup4 pandas jupyterlab
pip freeze > requirements.txt              # Saves exact installed package versions
````

Start JupyterLab from the repository root so relative paths like `data/raw/...` stay anchored at the project root:

````bash
cd ~/dis/DIS-3.3-Data-Integration
jupyter lab --notebook-dir="$PWD"
````

## 2. Initial Git Setup & Clone
Clones the repository from GitHub and configures your local Git author identity and default branch name:

````bash
git clone https://github.com/<org-or-user>/DIS-3.3-Data-Integration.git ~/dis/DIS-3.3-Data-Integration
cd ~/dis/DIS-3.3-Data-Integration
git config --global user.name "<Your Name>"
git config --global user.email "<your-email@example.de>"
git config --global init.defaultBranch main
git config --global --list                 # Verifies global Git settings
````

## 3. Repository Ignore Rules (`.gitignore`) & Shared Raw Data
`.gitignore` keeps `.venv/`, `.ipynb_checkpoints/`, `data/raw/*.csv`, and `src/data/` out of Git. Share `data/raw/mojo_world_2000_2026.csv` separately (e.g., team cloud/archive) and place it at the exact same relative path `data/raw/mojo_world_2000_2026.csv`:

````bash
cd ~/dis/DIS-3.3-Data-Integration
git status                                 # Checks tracked/untracked files
git check-ignore -v data/raw/mojo_world_2000_2026.csv  # Shows which rule ignores the CSV
````

## 4. Recorded Commits on `main`
- `7a07a23` – Add Box Office Mojo notebook, scraping docs, and gitignore
- `2b4c597` – Translate scraping documentation to English
- `d9e1bde` – Add English markdown steps and scraper code to test notebook
- `f34f781` – Add Step 6 to retry missing IMDb IDs in notebook
- `d7c89c9` – Update box office notebook and ignore `src/data`

## 5. Scraper Notebook & Raw Data Verification
Verifies that the scraper notebook (`src/box_office_scraper.ipynb`) and the local raw CSV (`data/raw/mojo_world_2000_2026.csv`, 1,350 movies + header = 1,351 lines) are present:

````bash
cd ~/dis/DIS-3.3-Data-Integration
ls -lh src/box_office_scraper.ipynb data/raw/mojo_world_2000_2026.csv
wc -l data/raw/mojo_world_2000_2026.csv
git status
````

## 6. Ongoing Git Workflow
Use this routine for follow-up work such as merging IMDb TSV files or cleaning/enriching data:

````bash
cd ~/dis/DIS-3.3-Data-Integration
git status
git add .
git commit -m "Describe your change here"
git push origin main
````

## Directory Tree Verification
Checked the repository directory structure (`data`, `datasets`, `docs`, `src`) while excluding hidden folders (`.git`, `.venv`, etc.) so the project layout is clear and reproducible. Because `tree` is not installed by default in Git Bash, `find` with `-maxdepth 3` and `sort` is used as a clean alternative:

```bash
find . -maxdepth 3 -not -path '*/.*' -not -path './.venv*' | sort
```

## Local Backup & Ignored Raw Data
Kept raw data files (such as `mojo_world_2026.csv` and `mojo_world_2000_2026.csv`) and local environments out of Git via `.gitignore`, and backed up local files outside the repository in `~/dis/sicherung`:

```bash
mkdir -p ~/dis/sicherung && cp data/raw/mojo_world_2026.csv ~/dis/sicherung/ && cp box_office_test.ipynb ~/dis/sicherung/
ls -la ~/dis/sicherung
```
