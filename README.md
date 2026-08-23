# 🐧 Penguin Species Classification with Logistic Regression

A machine learning project that classifies **Palmer Archipelago penguin species** using **Logistic Regression**. The model achieves **100% accuracy** on the test set, distinguishing between three penguin species based on physical measurements and isotope data.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Results](#results)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [License](#license)

---

## Overview

This project demonstrates a complete machine learning pipeline for multiclass classification using scikit-learn's `LogisticRegression`. The goal is to predict the species of a penguin — **Adelie**, **Chinstrap**, or **Gentoo** — given a set of numerical features derived from the [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/) dataset.

---

## Dataset

| Property | Details |
|---|---|
| **Source** | `penguins_lter.csv` — Palmer Station LTER |
| **Raw Samples** | 344 |
| **Samples After Cleaning** | ~320 (varies after dropping NaN / erroneous rows) |
| **Original Features** | 17 |
| **Features Used** | 6 (numerical only) |

### Target Variable

| Species | Count (approx.) |
|---|---|
| Adelie | 152 |
| Gentoo | 124 |
| Chinstrap | 68 |

### Features Used for Modeling

| Feature | Type |
|---|---|
| Culmen Length (mm) | float64 |
| Culmen Depth (mm) | float64 |
| Flipper Length (mm) | float64 |
| Body Mass (g) | float64 |
| Delta 15 N (o/oo) | float64 |
| Delta 13 C (o/oo) | float64 |

---

## Project Workflow

### 1. Data Loading & Exploration

- Load the dataset with **pandas**
- Inspect shape (`344 × 17`), data types, and summary statistics
- Examine missing values and value distributions per column

### 2. Data Cleaning

- **Drop irrelevant columns**: `studyName`, `Sample Number`, `Individual ID`, `Date Egg`, `Comments`, `Region`, `Stage`, `Island`, `Clutch Completion`, `Sex`
- **Handle erroneous values**: remove the row where `Sex == '.'`
- **Drop remaining NaN rows** using `dropna()`
- **Simplify species names**: extract the first word from the full scientific name (e.g., `"Adelie Penguin (Pygoscelis adeliae)"` → `"Adelie"`)

### 3. Exploratory Data Analysis (EDA)

- **Histogram** of Culmen Length by species using `seaborn.histplot` with KDE
- **Pairplot** of all numeric features colored by species using `seaborn.pairplot`

### 4. Feature Engineering & Preprocessing

- Separate features (`X`) and target (`y`)
- **Train/Test split** with `train_test_split` (default 75/25 split, `random_state=42`)
- **Feature scaling** with `StandardScaler` (fit on train, transform both train and test)

### 5. Model Training & Evaluation

- Train a `LogisticRegression` model on the scaled training data
- Predict on the scaled test set
- Evaluate with **accuracy score**, **classification report**, and **confusion matrix heatmap**

---

## Results

The Logistic Regression classifier achieved **perfect scores** on the test set:

| Metric | Adelie | Chinstrap | Gentoo | Overall |
|---|---|---|---|---|
| **Precision** | 1.00 | 1.00 | 1.00 | — |
| **Recall** | 1.00 | 1.00 | 1.00 | — |
| **F1-Score** | 1.00 | 1.00 | 1.00 | — |
| **Support** | 38 | 14 | 29 | 81 |
| **Accuracy** | — | — | — | **1.00** |

> **Note:** The perfect accuracy is likely a result of the penguin species being well-separated in the feature space and the relatively small dataset size. For production use cases, cross-validation and additional evaluation strategies are recommended.

---

## Technologies Used

| Library | Purpose |
|---|---|
| [Python 3](https://www.python.org/) | Programming language |
| [pandas](https://pandas.pydata.org/) | Data loading & manipulation |
| [NumPy](https://numpy.org/) | Numerical operations |
| [Matplotlib](https://matplotlib.org/) | Data visualization |
| [Seaborn](https://seaborn.pydata.org/) | Statistical data visualization |
| [scikit-learn](https://scikit-learn.org/) | ML pipeline — preprocessing, model, evaluation |

---

## Getting Started

### Prerequisites

- Python 3.8+
- pip or conda

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/<your-username>/penguins_logistic_regression.git
   cd penguins_logistic_regression
   ```

2. **Install dependencies:**

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. **Run the notebook:**

   ```bash
   jupyter notebook app.ipynb
   ```

---

## Project Structure

```
penguins_logistic_regression/
├── app.ipynb              # Main Jupyter notebook with full pipeline
├── penguins_lter.csv      # Palmer Penguins dataset
└── README.md              # Project documentation (this file)
```

---

## License

This project is open-source and available for educational purposes.

The Palmer Penguins dataset was collected and made available by [Dr. Kristen Gorman](https://www.uaf.edu/cfos/people/faculty/detail/kristen-gorman.php) and the [Palmer Station LTER](https://pallter.marine.rutgers.edu/), a member of the [Long Term Ecological Research Network](https://lternet.edu/).
