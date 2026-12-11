# Transfermarkt Scraper

A Python web scraper that builds a dataset of football players from [transfermarkt.com](https://www.transfermarkt.com): who they are, where they play, and what they're worth.

## Context

I built this in 2017–2018 for **Marakana Sports**, a San Francisco startup I co-founded and worked at as CTO. Our goal was to make soccer scouting easier, and to help discover talent in remote places that often don't get these opportunities.

The first step was data-driven research into which traits make a player more likely to have a successful career. This scraper collected the player data for that research. With what we learned, we built **Combine.ai**, a mobile app where players measured their skills with computer vision and mini-games, competed in a global ranking, and got noticed by scouts. You can read more about it in [my portfolio](https://ramislao.craftedmayhem.studio/).

The second version walked the whole site: **188 countries, 539 leagues, 5,393 teams and about 118,000 players**.

> ⚠️ This is a 2018 project. Transfermarkt has changed its pages since then, so the scraper will most likely not work as is. It's here as a record of the work, not as a maintained tool.

## What it collects

One row per player, saved as both TSV and CSV:

| Name | Date of birth | Place of birth | Age | Height | Shoe size | Nationality | Position | Foot | Current club | Current market value | Highest market value |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ederson | Aug 17, 1993 | Osasco (SP), Brazil | 24 | 1,88 m | Undefined | Brazil, Portugal | Goalkeeper | left | Manchester City | 22,00 Mill. EUR | 22,00 Mill. EUR |

Any field the page doesn't have is saved as `Undefined`.

## How it works

The scraper goes down the site one level at a time. Each step saves its list of URLs to a file, and the next step reads that file:

```
countries  →  leagues (tiers)  →  teams  →  players  →  player data
```

Because each step saves its results, a crash or a failed request doesn't lose the work already done:

- Every step can **restart from a given index**, so a run of thousands of pages can pick up where it stopped.
- Each page gets **up to 5 attempts**. Pages that still fail are written to a log with their index, to retry later.
- Requests are **spaced out by 1–2 seconds**, to keep the load on the site low.
- Duplicate player URLs (players listed by more than one team) are removed before the last step.

## Two versions

**Version 1 (2017):** [`transfermarkt_scraping.py`](transfermarkt_scraping.py). A single script, using `requests` and Beautiful Soup. It covers the first and second tiers of 19 countries. Its results, about 19,000 players, are in [`mini_scraping_results/`](mini_scraping_results/).

**Version 2 (2018):** the scripts below, one per step. This version loads each page in a real browser with **Selenium**, covers every country, and can be stopped and resumed.

| Step | Script | Output |
|---|---|---|
| 1 | [`get_countries_urls.py`](get_countries_urls.py) | `data/countries_urls.txt` |
| 2 | [`get_tiers_urls.py`](get_tiers_urls.py) | `data/tiers_urls.txt` |
| 3 | [`get_teams_urls.py`](get_teams_urls.py) | `data/teams_urls.txt` |
| 4 | [`get_players_urls.py`](get_players_urls.py) | `data/players_urls.txt` |
| 5 | [`get_data.py`](get_data.py) | the player dataset, as TSV and CSV |

Shared code is in [`helper_functions.py`](helper_functions.py) (file writing and text cleanup) and [`selenium_func.py`](selenium_func.py) (starting and stopping the browser).

## Running it

Version 2 runs on **Python 2.7**. The Conda environment is in [`scraper.yml`](scraper.yml):

```
conda env create -f scraper.yml
conda activate scraper
```

1. Download the [ChromeDriver](https://chromedriver.chromium.org/downloads) that matches your Chrome version. Set its path in `PATH_TO_DRIVER` and your browser's path in `PATH_TO_BROWSER`, both in `selenium_func.py`. (The `chromedriver` in this repo is a 2018 macOS build.)
2. Run the steps in order: `python get_countries_urls.py`, then tiers, teams and players.
3. Before step 5, call `clean_players()` in `get_data.py` once, to remove duplicate players.
4. Run `python get_data.py`. To resume a stopped run, pass the index from the log to `get_players_data()`.

To scrape only some countries, pass a list of names (as written in [`data/countries_dict.txt`](data/countries_dict.txt)) to `iterate_through_countries()` instead of `"ALL"`.

## Built with

Python · Beautiful Soup · lxml · Selenium · Requests · Unidecode
