# Cinema-beyond-Hollywood
![Cinema-beyond-Hollywood Banner](docs/images/banner.jpg)
![Course](https://img.shields.io/badge/Course-DIS3.3%20Data%20Integration-blue)
![Film Years](https://img.shields.io/badge/Film%20Years-2000--2026-informational)
![Dataset](https://img.shields.io/badge/Films-1%2C350-success)
## Topic
Has Cinema Gone Global? Origin, Reception and Commercial Success of Films since 2000

## About
This repository was created as part of the course
[DIS3.3 Data Integration](https://github.com/breuert/data-integration)
(Winter 2026/27, TH Köln) by [breuert](https://github.com/breuert).

**Jump to:** [Team](#team) · [Roadmap](#roadmap) · [Research Questions](#research-questions) · [Definitions](#definitions) · [Risks and Mitigations](#risks-and-mitigations)

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

- **Python:** Scraping scripts, data cleaning, enrichment, and analysis (`src/` and notebooks)
- **Jupyter:** Interactive exploration, data checks, and notebook workflows
- **Git:** Version control and team collaboration on GitHub

## Team
| Icon | Name | GitHub |
| :---: | :--- | :--- |
| <img src="https://github.com/fespiegel.png?size=40" width="24" style="border-radius:50%" alt="fespiegel"> | Finn Spiegel | [fespiegel](https://github.com/fespiegel) |
| <img src="https://github.com/marlonasah.png?size=40" width="24" style="border-radius:50%" alt="marlonasah"> | Marlon Asah | [marlonasah](https://github.com/marlonasah) |
| <img src="https://github.com/1sra4.png?size=40" width="24" style="border-radius:50%" alt="1sra4"> | Israel Nitu | [1sra4](https://github.com/1sra4) |
| <img src="https://github.com/Saichiiro2133.png?size=40" width="24" style="border-radius:50%" alt="Saichiiro2133"> | Jonas Völler | [Saichiiro2133](https://github.com/Saichiiro2133) |

## Roadmap

Our roadmap as a [Kanbanboard](https://github.com/users/fespiegel/projects/1)

- [x] **Milestone 1 (13.11.26): Roadmap** – topic, datasets with licences, research questions, plan
  - [x] Finding a topic that suits the task (see [ideas.md](https://github.com/fespiegel/DIS-3.3-Data-Integration/blob/main/ideas.md) for the ideas we considered)
  - [x] Forming a team and creating the repository
  - [x] Inviting breuert as collaborator
  - [x] Adding `AI_USAGE.md`
  - [x] Formulating research questions and definitions ("Hollywood", "box office", ...)
  - [x] Selecting data sources and listing the licence of every source
  - [x] Planning the pipeline (Obtain → Scrub → Explore → Model → Interpret) for Milestone 2 & 3
  - [x] Listing risks and mitigation
  - [x] Adding `LICENSE`
  - [x] Adding `About`
  - [x] Sending e-mail to breuert: project name, full names, student IDs and GitHub handles of all members
- [ ] **Milestone 2 (18.12.26): Dataset** – enriched dataset, pipeline prototype, documentation (presented at the World Café, +10 bonus points)
  - Fixed deliverables:
    - [ ] Roadmap for getting our final dataset
        - [x] upload IMDB ratings dataset
        - [x] scrape box office mojo worldwide box office data w/ IMDB ID
            - [x] find out how to scrape data from a hyperlink nested within an entry 
        - [x] get original language/region from TMDB API via IMDB ID
            - [x] find out how to get IMDB ID via TMDB API
        - [x] add licenses where needed
    - [x] Jupyter notebook in the repository
    - [ ] Present at the World Café
        - [ ] finished Dataset (does not need to be analyzed, we only need to have the dataset itself by Dec 18)   
        - [ ] Roadmap for Data Interpretation and Presentation
- [ ] **Milestone 3 (25.01.27): Presentation (exam)** – analysis, hypothesis tests, visualisations, demo notebook
  - [ ] Data analysis, hypothesis tests and visualisations
  - [ ] Running notebook for the live demo
  - [ ] Slides
  - [ ] Project documentation in the repository
  - [ ] Final repository state before the deadline (22.01.27, 23:59 – to be confirmed)
     
## Research Questions

1. **Globalization:** Has the share of non-US films among the top-grossing films of each year
   increased between 2000 and 2025?
2. **Recognition:** Are non-US films rated differently than US films (IMDB user ratings)?
3. **Success and reviews:** Is box office performance related to review scores, and does this
   relationship differ between US and non-US films?

## Definitions

**Box Office** - A term used to refer to the revenue any film generates during its theatrical run in $USD. Usually the box office records are reported domestically and those numbers are then tallied up to show how much any given film grossed worldwide.

For our project, domestic box office records refer to the US market (including CA) as reported by BoxOffice Mojo.

**Ratings and Accolades** - Aggregate Rating sites like IMDB, Letterboxd or Rotten Tomatoes allow their users to give any movie they watched a rating. The average, sometimes weighted, rating a film is them calculated by taking all user ratings for any given film on a site into account to create an aggregate user score. Rotten Tomatoes also showcasess a aggregrate score for critic ratings. 

This project also takes the best picture nominees and winners at the academy awards, the OSCARS, into account when evaluating the critical reception of any given film.

## Risks and Mitigations

| Risk | Mitigation |
|---|---|
| **IMDb terms:** only personal, non-commercial use; no republishing or building a film database; IMDb may withdraw permission at any time ([terms](https://help.imdb.com/article/imdb/general-information/can-i-use-imdb-data-in-my-software/G5JTRESSHJBBHTGX), checked 11.11.2026) | Attribution added to a license.md file in each datasets directory |
| **Box office sources:** Box Office Mojo is operated by IMDb, so its [conditions](https://www.boxofficemojo.com/conditions/) refer to the [IMDb Conditions of Use](https://www.imdb.com/conditions), which do not allow scraping of the website (checked 11.11.2026) | Publishing the Box Office Mojo Dataset is against IMDB Pro T&Cs, the data will be used for analysis but it will not be provided as part of this repository |
| **Missing budget:** especially for non-US films | We leave budget out and only use box office, because budget is missing for too many films. Using it would not give all films the same conditions. |

