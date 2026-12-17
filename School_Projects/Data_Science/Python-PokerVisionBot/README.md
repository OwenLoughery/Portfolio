# PokerVisionBot (DATA 4620)

**Technologies:** Python, Ultralytics YOLO11n, PyTorch, OpenCV, Label Studio, Streamlit, eval7, pytest, GitHub Actions

A Texas Hold'em training app that reads cards from a phone photo and explains the hand: what you have, draws and outs, your chance of winning, pot odds, and a suggested action with the reasoning behind it.

A YOLO11n model trained on synthetic card images scored 0.99 mAP50 on synthetic validation data but missed many cards in real photos. To close that gap, we recorded our own phone video sessions of real hands, labeled frames with help from Label Studio, and fine-tuned the model on crops of those photos. One session, recorded by a different person at a different table with a different phone, was set aside before training and only used for the final test.

**Held-out test (118 frames):**

| Model | Trained on | Cards found | Frames with every card found |
|---|---|---:|---:|
| Synthetic only | synthetic images | 72.5% | 63 / 118 |
| train_v1 | + crops of one real session | 99.6% | 117 / 118 |
| Final model | + crops of a second real session | 100% | 118 / 118 |

The app is tested with 227 pytest tests that run in GitHub Actions on every push, and it's deployed on Streamlit Community Cloud.

**Live app:** https://pokervisionbot.streamlit.app/ (no cards nearby? Tap **Try the sample hand**)

**Repository:**  
https://github.com/OwenLoughery/PokerVisionBot

**Key files:** `app/main.py`, `poker/`, `notebooks/07_final_test.ipynb`
