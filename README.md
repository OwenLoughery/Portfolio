# Owen Loughery | Data Science Portfolio

Data science and machine learning projects covering computer vision, predictive modeling, large-scale data work, statistical analysis, and more.
Below are some highlights. Click any project for a summary and links to the full code and write-ups!

## Machine Learning & Computer Vision
- **[PokerVisionBot](School_Projects/Data_Science/Python-PokerVisionBot)**:
  A poker training app that reads cards from a phone photo with a YOLO11n model and explains the hand.
  On a held-out session from a different person, table and phone, a model trained only on synthetic images found 72.5% of cards,
  while the final model, trained on our own labeled photos as well, found every card in all 118 frames.
  Try the [live app](https://pokervisionbot.streamlit.app/). *Python, Ultralytics YOLO, Label Studio, Streamlit, pytest.*
- **[Post-Disaster Satellite Image Classification](School_Projects/Data_Science/Python-FMOW_Disaster_Classification)**:
  Satellite image classifier for 8 disaster response categories, comparing logistic regression, a CNN trained from scratch,
  and a fine-tuned ResNet-18. Custom boto3/S3 pipeline over the 200 GB+ fMoW dataset. Test macro-F1: 0.188, then 0.505, then 0.653.
  *Python, PyTorch, scikit-learn, AWS S3.*
- **[r/place 2022 Canvas Analytics](School_Projects/Data_Science/Python_large-dataset-analysis)**:
  Predicts whether a pixel placed on Reddit's r/place canvas survives 30 minutes, using about 160M placements (~21.7 GB)
  and features built only from earlier events. A Random Forest tested on later placements reached ROC-AUC 0.75,
  with SHAP to explain the predictions. *Python, DuckDB/SQL, Random Forest, SHAP.*
- **[Automotive Stock Pattern Analysis](School_Projects/Data_Science/Python-Automotive_Project)**:
  Seasonal pattern detection and company clustering on 15 years of stock data.
  *Python, KNN, K-Means, scikit-learn.*

## Large-Scale Data & Analytics
- **[Steam Review Backlash Analysis](School_Projects/Data_Science/Python-steam_review_dips_project)**:
  Who writes negative reviews when a game's Steam rating suddenly crashes? An analysis of 113.9M reviews (~40 GB).
  In sentiment dip months, negative reviewers had a median of 87.3 hours played, compared with 7.6 hours in other months.
  *Python, DuckDB, SQL, Parquet.*
- **[Student Survey Analytics](School_Projects/Data_Science/SQL-student_survey_analytics_project)**:
  Cloud-hosted survey analytics web app. *SQL Server (Azure), stored procedures, C#, ASP.NET.*
- **[GapMinder Demographic Analysis](School_Projects/Data_Science/R-GapMinder_Project)**:
  Statistical modeling of female education vs. fertility across countries. *R, Quarto.*

## Industry Internships (Summer 2025)
- **[GoPro, Data Analyst Intern](Internship_Work/GoPro)**:
  Built a sponsorship media dataset and an ROI model to guide event sponsorship decisions.
- **[ALT Sports Data, Data Science Intern](Internship_Work/ALT_Sports_Data)**:
  Worked on improving a predictive model for competitive surfing by analyzing how scores relate to contest location. *R.*

## Computer Science Foundations
- **[Java Virtual World Simulation](School_Projects/Computer_Science/Java-Virtual_World_Final_Project)**:
  Object-oriented Java simulation built over a full quarter: refactored a large codebase, added A* pathfinding
  with the Strategy pattern, and built interactive world events. *Java.*
- **[Data Structures Projects](School_Projects/Computer_Science/Python-Data_Structures_Projects)**:
  Implementations built from scratch: Huffman encoder/decoder, hash table concordance,
  graph algorithms, expression evaluator. *Python.*
