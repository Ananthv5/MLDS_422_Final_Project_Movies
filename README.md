# MLDS_422_Final_Project_Movies
 
A model that predicts a movie's **critic rating (0–100)** before the movie is released, using only information that is available before the first critic or audience review is posted.
 
## Who would use this
 
The main users are **movie distributors** (for example, A24 or Netflix). At a film festival premiere such as Cannes or Sundance, before any reviews exist, a distributor deciding whether to bid on a film could use the predicted critic score to decide:
 
- how much to pay to acquire the film
- when to release it (awards season in November and December, or off-season)
- where to release it (theaters or streaming)
- how much to spend on marketing
 
At that point the model can use the director's past critic scores, genre, runtime, MPAA rating and planned release date. Box office results, audience scores and critic reviews don't exist yet, so the model never uses them.
 
## Repository structure
 
```
MLDS_422_Final_Project_Movies/
├── data/
│   ├── raw/                  # Untouched copies of the five database tables
│   │   ├── movies.csv
│   │   ├── genres.csv
│   │   ├── directors.csv
│   │   ├── movie_directors.csv
│   │   └── ratings.csv
│   └── processed/            # Cleaned and model-ready data
│       ├── movies_combined.csv       # One row per movie, all tables joined
│       ├── train.csv                 # Movies released before 2010 (9,778), with director features
│       ├── test.csv                  # Movies released in 2010 or later (6,070), with director features
│       ├── genres_clean.csv          # Genre labels standardized
│       └── training_df_features.csv  # Training features (Q12 + Q13)
├── notebooks/
│   ├── load_data.ipynb            # 1. Pull tables from PostgreSQL, save to data/raw/
│   ├── data_cleaning.ipynb        # 2. Clean each table, combine into one table
│   ├── EDA.ipynb                  # 3. Exploratory analysis of pre-2010 movies
│   ├── Feature_Engineering.ipynb  # 4. Train/test split, leakage checks, features
│   └── modeling.ipynb             # 5. Baseline + 6 linear regression models
├── requirements.txt
├── LICENSE
└── README.md
```
 
## Setup
 
1. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. `load_data.ipynb` connects to the course PostgreSQL database (`everything2026` on `pg.mlds.northwestern.edu`). Create a `.env` file in the project root with your credentials. **Do not commit this file.**
   ```
   PG_USER=your_username
   PG_PASSWORD=your_password
   ```
 
## How to run
 
Run the notebooks in this order. Each one reads files written by the previous one.
 
| Step | Notebook | Reads | Writes |
|---|---|---|---|
| 1 | `load_data.ipynb` | PostgreSQL database | `data/raw/*.csv` |
| 2 | `data_cleaning.ipynb` | `data/raw/*.csv` | `data/processed/movies_combined.csv` |
| 3 | `EDA.ipynb` | `movies_combined.csv` | (charts and tables only) |
| 4 | `Feature_Engineering.ipynb` | `movies_combined.csv`, `data/raw/genres.csv` | `train.csv`, `test.csv`, `genres_clean.csv`, `training_df_features.csv` |
| 5 | `modeling.ipynb` | the four files from step 4 | (model results) |
 
## Data
 
Five tables from the database, linked by `movie_id` (and by `director_id` between directors and movie_directors):
 
| Table | Rows | One row is |
|---|---|---|
| `movies` | 16,663 | a movie: title, synopsis, MPAA rating, theater and streaming dates, runtime |
| `ratings` | 16,693 | a movie's critic rating, critic count, audience rating, audience count and snapshot date |
| `genres` | 37,210 | one movie–genre pair (a movie can have several genres) |
| `movie_directors` | 18,856 | one movie–director pair (bridge table) |
| `directors` | 9,003 | a director's ID and name |
 
## Data cleaning (`data_cleaning.ipynb`)
 
- **MPAA ratings:** standardized spelling variants (`PG-13`, `pg-13` → `PG13`; `NC-17` → `NC17`; `Not Rated` → `NR`). Missing ratings stay missing, because "unknown" isn't the same as "not rated."
- **Century error in dates:** two-digit years had been read into the wrong century, so theater dates ran up to 2069. I shifted 1,563 dates from 2020 or later back by 100 years. Release years now run from 1920 to 2019, and 2019 is a partial year.
- **Missing theater dates:** 815 movies (4.9%) have no theater date, and almost all of them have a streaming date. I flagged them with `theatrical_release = 0` instead of making up dates.
- **Runtimes:** 41 runtimes under 40 minutes (such as 1-minute errors and TV specials) were set to missing.
- **Directors:** removed 16 duplicate movie–director rows, then attached director names through the bridge table.
- **Ratings:** removed 30 ratings with no matching movie (IDs 90001–90030) and set 9 audience ratings above 100 to missing.
- **Genres:** stripped extra spaces and merged spelling variants (`Mystery and Suspense`, `Sci-Fi & Fantasy`, `kids & family`), which left 21 genres.
### Combining the tables into one row per movie
 
The goal is a single table, `movies_combined.csv`, with **one row per movie**. `movies` already has one row per movie, so every other table is joined onto it with a **left join** on `movie_id`. A left join keeps all 16,663 movies, even ones with no director or genre.
 
**Step 1: Bring each table down to one row per movie before joining.** `ratings` already has one row per movie after cleaning, but directors and genres don't:
 
| Table | Rows before | Movies covered | What I did |
|---|---|---|---|
| `ratings` (cleaned) | 16,663 | 16,663 | Nothing more needed; `movie_id` is unique |
| `movie_directors` + `directors` | 18,840 movie–director links | 16,548 | Grouped by `movie_id`: names joined into `director_names`, count kept in `n_directors` |
| `genres` (cleaned) | 37,210 movie–genre pairs | 16,606 | Grouped by `movie_id`: labels joined into `genres`, count kept in `n_genres` |
 
Without this step a movie would be repeated once for every director × genre combination. For example, a movie with 2 directors and 3 genres would become 6 rows, which would inflate counts and skew averages.
 
**Step 2: Join one table at a time and check the shape after each join.**
 
| Step | Rows | Columns |
|---|---|---|
| `movies` (cleaned) | 16,663 | 10 |
| + ratings | 16,663 | 16 |
| + directors | 16,663 | 18 |
| + genres | 16,663 | 20 |
 
The row count never changes, so no movie was duplicated or lost. Only columns were added. In the final table, `movie_id` has no duplicates, every movie has a critic rating, 115 movies have no director listed and 57 have no genre (left as missing).
 
**Step 3: Save.** The combined table is written to `data/processed/movies_combined.csv` with `to_csv` (16,663 rows × 20 columns). The raw files in `data/raw/` are never overwritten.
 
## Exploratory analysis (`EDA.ipynb`)
 
Focused on movies released in theaters before 2010. "Popular" movies are those with more audience reviews than the pre-2010 average.
 
- Among all pre-2010 movies, the top critic and audience scores go to little-known films with few reviews. Limiting the list to popular movies gives titles that make more sense (for example, *Toy Story 2*, *The Godfather*).
- PG-13 (42%) and R (32%) make up about three quarters of popular movies.
- Audiences rate popular movies higher than critics do for every MPAA rating except G. The gap is largest for PG-13 (critics about 49, audiences about 60).
- G-rated films get the highest average scores from both critics (about 78) and audiences (about 73).
- Popular releases peak in June and December.
- Critics rate niche genres (Documentary, Musical & Performing Arts, Western, Cult Movies) highest, while mainstream genres (Comedy, Action & Adventure) are the most common among popular movies.
- Older films, especially those from before 1980, tend to have higher critic ratings. Critic review counts rise sharply after about 2000.
 
## Feature engineering (`Feature_Engineering.ipynb`)
 
**Train/test split (by time):** training = movies released in theaters **before 2010** (9,778); test = **2010 and later** (6,070). The 815 movies with no theater date were excluded, because without a date there's no way to know which side of 2010 they belong on, and guessing could put future movies into training.
 
**Leakage:** dropped `audience_rating`, `audience_count`, `has_audience_rating` and `critic_count`, because they only exist after reviews are posted.
 
**Director track record (built without leakage):** averaging a director's critic rating over *all* of their movies would include the movie being predicted and movies released after it, which wouldn't be known at prediction time. Instead, `director_avg_rating` is the average critic rating of the director's **earlier** movies only:
 
1. Train and test are stacked together and sorted by theater date, so a 2012 movie can use the director's 2008 movie, but never the other way around.
2. For each director, `shift()` moves ratings down one row so the movie's own rating is excluded, and `expanding().mean()` averages everything before it.
3. Movies with no earlier film by the same director get the **training** mean (60.28), and `director_history` = 0 flags them. 53% of training movies and 46% of test movies have a history.
 
The grouping uses the `director_names` string, so a movie with several directors is matched only to earlier films by the same set of directors.
 
`train.csv` and `test.csv` are saved after this step, so they contain `director_avg_rating` and `director_history` and don't contain the leaky columns.
 
**Features:**
 
| Feature | Description |
|---|---|
| `runtime_in_minutes` | Runtime; missing values filled with the training median |
| `kid_friendly` | 1 if rated G or PG |
| Genre dummies (21) | One 0/1 column per genre |
| `long_film` | 1 if runtime is 120 minutes or more |
| `summer_release` | 1 if released May–August |
| `awards_season` | 1 if released October–December |
| `director_avg_rating`, `director_history` | Director track record (see above) |
 
The test set gets the same transformations. Its genre columns are aligned to the training genre columns, and missing runtimes are filled with the **training** median.
 
## Modeling and results (`modeling.ipynb`)
 
All models are scored on the test set (movies from 2010 on).
 
| Model | Features | R² | MAE | RMSE |
|---|---|---|---|---|
| 0 | Baseline: predict the training mean | 0.000 | 24.35 | 28.33 |
| 1 | runtime | 0.002 | 24.36 | 28.30 |
| 2 | + kid_friendly | 0.002 | 24.39 | 28.31 |
| 3 | + genre dummies | 0.151 | 22.04 | 26.10 |
| 4 | + summer_release, awards_season | 0.152 | 22.01 | 26.08 |
| 5 | + long_film | 0.158 | 21.92 | 25.99 |
| **6** | **+ director_avg_rating, director_history** | **0.209** | **21.12** | **25.20** |
 
**Takeaways:**
 
- **Model 6 performs best**, lowering RMSE from 28.3 to 25.2 points compared with the baseline.
- **Genre** gives the first big improvement. Classics, Documentary, Art House & International, Animation and Drama raise predicted ratings, while Action & Adventure, Comedy and Horror lower them.
- **Director track record** is the strongest single predictor (coefficient 0.44, p < 0.001).
- `long_film` is significant. Release-season features add little (p > 0.05).
 
## Possible improvements
 
1. **Better director features:** give each director in a multi-director movie their own history, add a count of the director's previous films, and use the `movie_info` synopsis as text features (TF-IDF).
2. **Release year and non-linear effects:** add `release_year` and add interaction terms.
3. **Hindsight labels and regularization:** test the model without labels like "Classics" and "Cult Movies," which are often assigned after a film is already well regarded. Use Ridge or Lasso regression, tuned with time-based cross-validation.

## Peer Review

* Issue I received: https://github.com/Ananthv5/MLDS_422_Final_Project_Movies/issues/13
* Pull request I received: (https://github.com/Ananthv5/MLDS_422_Final_Project_Movies/pull/14)
* Issue I gave: https://github.com/ayushtharval2027/mlds-422-hw-final/issues/1
* Pull request I gave: https://github.com/Ananthv5/MLDS_422_Final_Project_Movies/pull/14
 
## License
 
MIT License. See [LICENSE](LICENSE).
 
