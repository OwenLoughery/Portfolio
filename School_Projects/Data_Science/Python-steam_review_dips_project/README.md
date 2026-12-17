# Steam Review Backlash Analysis

**Technologies:** Python, DuckDB, SQL, Parquet, pandas, statsmodels, Jupyter Notebook

Who writes negative reviews when a game's Steam rating suddenly crashes: newer players who bounced off the game, or experienced players? This project finds sentiment dip months (sudden drops in a game's positive review rate, in months with at least 5,000 reviews) and compares who reviewed during them with who reviewed in all other months.

**Dataset:** 113.9M Steam reviews (~40 GB CSV, from Kaggle), about 50.0M English reviews after cleaning with DuckDB

**Key finding:** negative reviewers in dip months had a median of 87.3 hours played at the time of review, compared with 7.6 hours for negative reviewers in other months. This is a pooled, descriptive comparison, not a causal one, since dips only show up in very large games.

**Repository:**  
https://github.com/OwenLoughery/Steam_Review_Dips_Analysis

**Key files:** `Report.md`, `EDA.md`, `preprocess.py`
