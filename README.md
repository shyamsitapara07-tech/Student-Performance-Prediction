# Student Performance Prediction

## Project Overview

The **Student Performance Prediction** project uses Machine Learning to predict students' performance scores based on different factors related to their study habits and daily routine.

The project focuses on understanding how study hours, previous scores, sleep hours, extracurricular activities, and sample question papers practiced relate to student performance.

## Dataset Information

The dataset contains **10,000 records and 6 columns**.

### Features

| Feature | Description |
|---|---|
| Hours Studied | Number of hours spent studying |
| Previous Scores | Student's previous academic scores |
| Extracurricular Activities | Participation in extracurricular activities (Yes/No) |
| Sleep Hours | Number of hours slept |
| Sample Question Papers Practiced | Number of sample papers practiced |
| Performance Score | Target variable to be predicted |

## Project Structure

```text
Student_Performance_Prediction/
│
├── Dataset/
│   └── Student_Performance.csv
│
├── EDA_Report/
│   └── EDA_Report.html
│
├── Python_code/
│   └── train.ipynb
│
└── README.md
```

## Data Cleaning and Preprocessing

The following preprocessing steps were performed:

- Inspected the dataset using head(), tail(), info(), and describe().
- Checked missing values and duplicate records.
- Removed duplicate records.
- Converted categorical values into numerical values.
- Used boxplots to inspect potential outliers.

## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset.

- Generated an automated EDA report using Sweetviz.
- Created a correlation matrix.
- Used boxplots to inspect the distribution of numerical features.

## Machine Learning Model

**Algorithm Used:** Linear Regression

The following steps were performed:

1. Selected independent and dependent variables.
2. Split the dataset into training and testing sets.
3. Used an 80:20 train-test split.
4. Trained the Linear Regression model.
5. Generated predictions on the test dataset.

## Model Evaluation

The model was evaluated using the following metrics:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Sweetviz
- Scikit-learn
- Jupyter Notebook

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/shyamsitapara07-tech/Student-Performance-Prediction.git
```

2. Open the project folder.

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn sweetviz scikit-learn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Python_code/train.ipynb` and run the notebook cells.

## Author

**Shyam Sitapara**

GitHub: [shyamsitapara07-tech](https://github.com/shyamsitapara07-tech)

---

*This project was developed for learning and practicing Data Analysis and Machine Learning concepts.*
