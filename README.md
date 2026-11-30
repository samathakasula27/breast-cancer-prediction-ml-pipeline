# Breast Cancer Prediction - ML Pipeline

End-to-end ML pipeline to classify breast cancer tumors as Malignant / Benign using Scikit-learn.

## What I did
- Data preprocessing with Pandas / NumPy
- Trained baseline model with Scikit-learn Pipeline (Scaler + Classifier)
- Evaluated on unseen test data using Accuracy, Precision, Recall, F1
- Reusable prediction function in predict.py
- Automated testing with pytest
- CI/CD with GitHub Actions

## How to run
pip install -r requirements.txt
python train.py
python predict.py
pytest -v test_model.py
