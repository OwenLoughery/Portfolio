# r/place 2022 Canvas Analytics (CSC 369)

**Technologies:** Python, DuckDB/SQL, Parquet, scikit-learn, Random Forest, SHAP, Plotly

A set of course tasks for **CSC 369** using Reddit's **r/place 2022** dataset: about 160M pixel placements in a ~21.7 GB CSV, converted to Parquet with DuckDB and queried with SQL so the full dataset never had to fit in memory. The work includes:
- Preprocessing the raw dataset into a smaller format ready for analysis
- Baseline behavioral summaries (color usage, sessions, first-time users)
- An irregular activity investigation grouped into "buckets" (pixel warfare, signs of task-specialized automation, a spike in first-time users)
- A machine learning model that predicts whether a pixel placement will **survive at least 30 minutes**, using only information available when it was placed, plus SHAP interpretation and interactive plots

**Result:** trained on earlier placements and tested on later ones, the Random Forest reached ROC-AUC 0.75 and an Average Precision of 0.44 for surviving pixels, compared with a 0.24 base rate.

**Repository:**  
https://github.com/OwenLoughery/rplace_2022-canvas-analytics
