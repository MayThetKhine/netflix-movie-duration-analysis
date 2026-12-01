# Are Netflix Movies Really Getting Shorter?

A statistical analysis of 5,377 Netflix movies to test whether movie lengths are really declining, or whether the trend is caused by Netflix adding more short-form content.

## The question

The average length of Netflix movies fell from about **103 minutes in 2011 to 90 minutes in 2020**. That could mean two very different things:

1. **A real trend:** filmmakers are making shorter feature films.
2. **A mix effect:** Netflix added more short titles (children's films, documentaries, stand-up specials), which pull the average down.

A content team deciding whether to fund shorter films needs to know which one is true.

## Data

- `netflix_data.csv`: 7,787 Netflix titles (movies and TV shows) with title, country, genre, release year and duration.
- Analysis focuses on **4,963 movies released 2000–2020** (earlier years have few titles, and 2021 is incomplete).
- **Feature films** = all movies except Children, Documentaries, Stand-Up and Uncategorized titles (3,391 movies).

## Methods

- **Cleaning:** kept movies only (TV show "duration" counts seasons), checked missing values and duplicates, flagged short-form genres.
- **Exploratory analysis:** yearly averages, short-form share by year, duration by genre.
- **Linear regression** (SciPy, scikit-learn): duration ~ release year, for all movies vs feature films.
- **Welch's t-test** with Cohen's d: feature films 2000–2009 vs 2010–2020.
- **One-way ANOVA** and **Kruskal–Wallis**: does duration differ by genre?
- **Within-genre regressions:** Dramas, Comedies and Action.

## Key findings

| Finding | Result |
|---|---|
| Decline across all movies | −1.42 min/year (p < 0.001) |
| Decline in feature films only | −1.05 min/year (p < 0.001) |
| Share of the decline due to content mix | ~26% |
| Short-form share of movies | 19% (2010) → 42% (2020) |
| Feature films, 2000–2009 vs 2010–2020 | 118.5 → 106.4 min (−12.1 min, p < 0.001, Cohen's d = 0.55) |
| Within-genre trends | Dramas −1.46, Comedies −0.96, Action −0.50 min/year (all p < 0.01) |
| Genre effect | ANOVA F = 315, p < 0.001 |

**Conclusion:** Netflix feature films really have become shorter, by roughly 10 minutes per decade. However, the headline average exaggerates the trend by about a quarter, because the catalogue now contains far more short-form content. Genre explains much more of a movie's length than release year does (year alone explains about 5% of the variation).

![Average movie length by year](images/avg_duration_by_year.png)

![Share of short-form titles](images/short_form_share.png)

![Duration by genre](images/duration_by_genre.png)

## Limitations

- Netflix's catalogue is not every film ever made, so results describe Netflix's library, not cinema overall.
- Older titles on Netflix are a selected sample, which may make older years look longer than typical films of that era.
- Each title has a single simplified genre, and release year differs from the date added to Netflix.
- Regression shows association over time, not cause.

## Dataset source

`data/netflix_data.csv` comes from the DataCamp guided project "Investigating Netflix Movies".
It contains 7,787 Netflix titles (movies and TV shows) with release year, duration, genre and country.

## Requirements

- Python 3.10 or newer
- pandas, numpy, matplotlib, seaborn, scipy, statsmodels (versions in `requirements.txt`)

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook netflix_analysis.ipynb
```

## Acknowledgement

Based on DataCamp's guided project *Investigating Netflix Movies* (completed as part of the DataCamp Data Scientist certification), extended with my own data cleaning, statistical testing and analysis.
