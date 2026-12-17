# Post-Disaster Satellite Image Classification (DATA 402)

**Technologies:** Python, PyTorch, scikit-learn, boto3/AWS S3, CNNs, ResNet-18 transfer learning, ImageNet pretraining

A satellite image classification project that sorts image tiles into 8 categories that matter for disaster response: visible damage (flooded roads, debris), critical infrastructure (hospitals, fire stations), and residential zones. The project compares three models where each one adds exactly one capability over the last: logistic regression on flattened pixels (baseline), a CNN trained from scratch (adds spatial structure), and a fine-tuned ResNet-18 (adds what it learned from ImageNet).

A custom `boto3` pipeline downloads only the needed images from the 200 GB+ fMoW dataset on AWS S3, then crops them to their bounding boxes, resizes them to 224x224, augments them, and handles class imbalance with weighted loss.

**Dataset:** Functional Map of the World (fMoW), RGB version, IARPA 2018

**Test set results (macro-F1):** Logistic Regression 0.188, CNN 0.505, ResNet-18 0.653

**Repository:**  
https://github.com/OwenLoughery/FMOW-Disaster-Image-Classification

**Key files:** `Final_Report.md`, `DisasterClassifier.ipynb`, `data_loader.py`
