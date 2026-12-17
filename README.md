# Student Performance Prediction

A supervised machine learning project that predicts whether a student will **Pass** or **Fail** based on study hours and attendance using a Decision Tree classifier.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/UDAYNANNAKA/Student_Performance_Prediction/blob/main/Student_Performance_Prediction.ipynb)

## Workflow & Key Features

- **Dataset**: In-memory dataset of 12 student records with two input features (`study_hours`, `attendance`) and a binary target (`result`: `Pass` / `Fail`).
- **Train/Test Split**: Stratified 80/20 split (`train_test_split` with `stratify=y`, `random_state=42`) producing 9 training records and 3 test records.
- **Model Training**: `DecisionTreeClassifier` (`max_depth=3`, `random_state=42`).
- **Evaluation**: Evaluated on the test set using `accuracy_score` (100.0% accuracy on the 3 test samples).
- **Inference & Persistence**: Demonstrates single-student prediction (`study_hours=6`, `attendance=75` -> `Pass`) and exports the trained model to `student_performance_model.pkl` using `joblib`.

## Tech Stack

- Python 3
- `pandas`
- `numpy`
- `scikit-learn` (`train_test_split`, `DecisionTreeClassifier`, `accuracy_score`, `classification_report`)
- `joblib`

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/UDAYNANNAKA/Student_Performance_Prediction.git
   cd Student_Performance_Prediction
   ```
2. Install the required packages:
   ```bash
   pip install pandas numpy scikit-learn joblib jupyter
   ```
3. Open and run `Student_Performance_Prediction.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

## Project Structure

```text
Student_Performance_Prediction/
├── README.md
└── Student_Performance_Prediction.ipynb
```
