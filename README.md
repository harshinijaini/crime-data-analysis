# Predicting Crime Hotspots Around LSU Football Games

**Master's Project — Harshini Jaini, Georgia State University**

Do college football game days change _where_ and _how much_ crime happens in a city? This project answers that using five years of real crime records from Baton Rouge, Louisiana, paired with the LSU football schedule — and then builds a model to flag the neighborhoods most likely to see a spike.

---

## What the project does

1. **Combines public data** — police reports, sheriff's office incidents, and traffic crashes for Baton Rouge, matched against every LSU game (opponent, home/away, win/loss).
2. **Finds the patterns** — compares game days vs. regular days, home vs. away games, and wins vs. losses to see how each shifts crime.
3. **Predicts hotspots** — a model that flags which ZIP codes are likely to see high incident counts for a given matchup, so resources can be planned ahead of time.

## Key findings

- Game days see a measurable jump in incidents compared to ordinary Saturdays, with the effect concentrated in a handful of ZIP codes near campus.
- Home games and losses are associated with higher incident counts than away games and wins.
- A small set of rival opponents consistently line up with the busiest days.
- The final model correctly separates high-crime ZIP codes from the rest **~62%** of the time — a meaningful signal given how rare the high-incident days are.

## How it was built

- **Data cleaning & merging** — pulled four messy public datasets into one consistent table (dates, ZIP codes, crime categories, locations).
- **Exploratory analysis** — charts and summary tables to surface the game-day patterns above.
- **Modeling** — a Random Forest classifier to predict high-incident ZIP codes, then a _balanced_ version to correct for the fact that most days are quiet and spikes are rare. Tuned with cross-validation.
- **Mapping** — interactive heatmaps of incident density around home games.

## Tech stack

`Python` · `pandas` · `scikit-learn` · `imbalanced-learn` · `matplotlib` / `seaborn` · `folium` · `NLTK`

## What's in this repo

| File                                   | What it is                                   |
| -------------------------------------- | -------------------------------------------- |
| `Predict_Crime_Incidents_Final.ipynb`  | The full analysis and model, start to finish |
| `Harshini_Jaini_MS_Project_Report.pdf` | Written report with methodology and results  |
| `MSProject_Final.pptx`                 | Presentation slides                          |
| `Datasets_Final/`                      | Supporting data (see note below)             |

> **Note on data:** The four largest raw crime files (30–100 MB each) are excluded from this repo to keep it lightweight. The notebook shows exactly how they're loaded and combined; the smaller derived datasets needed to follow along are included.

---

_Built as a graduate capstone project combining public-safety data with real-world event data to support proactive resource planning._
