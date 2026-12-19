# Student Grade Prediction

## Project Overview

This project uses Machine Learning to predict students' final grades (G3) based on their academic performance and study habits.

The project uses Linear Regression to train a prediction model using student performance data.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Dataset

The project uses the Student Performance Dataset (Math).

The dataset contains information such as:

- First period grade (G1)
- Second period grade (G2)
- Study time
- Previous failures
- Absences
- Final grade (G3)

## Machine Learning Model

- Algorithm: Linear Regression
- Training data: 80%
- Testing data: 20%

## Model Evaluation

- Mean Absolute Error (MAE): 1.34
- R² Score: 0.7822

## Project Structure

```text
Student_Grade_Prediction/
│
├── data/
│   └── student-mat.csv
│
├── Student_Grade_Prediction.ipynb
├── student_grade_model.pkl
└── README.md
```

## How to Run

1. Clone this repository.
2. Install the required libraries:
   `pip install pandas numpy matplotlib scikit-learn joblib`
3. Open the Jupyter Notebook.
4. Run the cells to train and test the model.

## Author

ASAAD110
