# Git History, Setup & Actions Log

This log documents the environment setup, Git configuration, ignore rules, and commit history for DIS-3.3-Data-Integration on branch main (origin/main).

## 1. Environment & Package Setup

- Created data folders (data/raw, data/processed) and virtual environment using Anaconda Python on Windows (python / python3 / py can point to Windows Store aliases):
  ~/anaconda3/python.exe -m venv .venv
  source .venv/Scripts/activate
  python --version
- Installed required packages and exported exact versions:
  pip install requests beautifulsoup4 pandas jupyterlab
  pip freeze > requirements.txt
- Started JupyterLab from the repository root so relative data paths stay anchored at the project root:
  cd ~/dis/DIS-3.3-Data-Integration
  jupyter lab --notebook-dir="$PWD"

## 2. Initial Git Setup & Clone

- Cloned https://github.com/fespiegel/DIS-3.3-Data-Integration.git into ~/dis/DIS-3.3-Data-Integration.
- Configured Git identity (using placeholders here) and default branch:
  git config --global user.name "<Dein Name>"
  git config --global user.email "<deine-email@beispiel.de>"
  git config --global init.defaultBranch main
  git config --global --list

## 3. Repository Ignore Rules (.gitignore)

- Excluded virtual environments, notebook checkpoints, scraped raw CSVs, and stray src/data/ folders from Git tracking so raw data stays in local/cloud storage rather than GitHub:
  .venv/
  .ipynb_checkpoints/
  data/raw/*.csv
  src/data/
- Verified ignore behaviour with:
  git status
  git check-ignore -v data/raw/mojo_world_2026.csv

## 4. Recorded Commits on main

- 7a07a23 - Add Box Office Mojo notebook, scraping docs, and gitignore: Added .gitignore, docs/scraping.md, and src/box_office_test.ipynb, then pushed to main.
- 2b4c597 - Translate scraping documentation to English: Updated docs/scraping.md and pushed to main.
- d9e1bde - Add English markdown steps and scraper code to test notebook: Updated src/box_office_test.ipynb and pushed to main.
- f34f781 - Add Step 6 to retry missing IMDb IDs in notebook: Added missing-ID retry logic in src/box_office_test.ipynb and pushed to main.
- d7c89c9 - Update box office notebook and ignore src/data: Updated .gitignore to ignore src/data/, saved notebook updates in src/box_office_test.ipynb, and pushed to origin/main.

## 5. Ongoing Git Workflow

For subsequent changes (such as IMDb TSV merging or further enrichment):
  cd ~/dis/DIS-3.3-Data-Integration
  git status
  git add <changed-code-or-docs>
  git commit -m "<clear description of change>"
  git push origin main
