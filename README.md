# AutoMLAgent

A command-line Python tool that automates the common steps of a machine learning workflow: inspecting a CSV file, cleaning and encoding the data, scaling it, finding the most relevant feature, training a model and reporting its performance.

Built as Project 02 for the Artificial Intelligence course (CIC-201) at UIT University.

## Features

- **Dataset overview:** shows columns, data types and non-null counts.
- **Text encoding:** converts string columns to numbers with `LabelEncoder`.
- **Missing values:** fills gaps automatically (for example, with the column mean).
- **Scaling:** optional, using `StandardScaler` or `MinMaxScaler` depending on the data.
- **Feature selection:** finds the feature most strongly correlated with the target.
- **Modelling:**
  - Regression with Linear Regression
  - Classification with Naive Bayes (Gaussian for continuous data, Categorical for discrete data)
- **Evaluation:**
  - Regression: MSE and R²
  - Classification: accuracy, confusion matrix and classification report
- **Visualisation:** plots the relationship between the best feature and the target.

## Requirements

- Python 3.7 or higher
- pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Installation

```bash
git clone https://github.com/SaniaTehseen/AutoMLAgent.git
cd AutoMLAgent
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Usage

1. Set the script to use your CSV file.
2. Run:

```bash
python AutoMLAgent.py
```

3. Follow the prompts:
   - Choose **Classification** or **Regression**
   - Enter the target column name
   - Choose whether to scale the data

## How It Works

```text
Load CSV → Inspect → Encode text → Fill missing values → Choose task and target
→ Scale (optional) → Find best feature → Train → Evaluate and visualise
```

## Example Results

### Regression: predicting student GPA

Dataset: 2,392 rows, 15 columns.

| Item | Result |
| --- | --- |
| Best feature | `Absences` (correlation -0.9193) |
| Scaler | MinMaxScaler |
| Mean Squared Error | 0.123 |
| R² | 0.853 |

![Absences vs GPA](images/regression_absences_gpa.png)

### Classification: three-class dataset

Dataset: 150 rows, 4 numeric features and 1 text target.

| Item | Result |
| --- | --- |
| Best feature | `C` (correlation 0.9031) |
| Scaler | StandardScaler |
| Model | Gaussian Naive Bayes |
| Accuracy | 93.33% |

![Feature C vs target](images/classification_c_target.png)

## Limitations

- Input must be a CSV file with unique column names.
- The user must specify the target column.
- A missing value in a text target column is currently encoded as a separate class. In the classification example above, this adds a fourth class and affects the reported metrics.

## Author

**Umar Ayaz**
