# Titanic Survival Prediction – Data Cleaning Project

Week 1 AI/ML Internship Mini-Project focused on inspecting, cleaning, visualizing, encoding, and exporting the Kaggle Titanic passenger dataset using Python and Jupyter Notebook (without training an ML model).

## Objectives

- Load and explore `data/train.csv` using `head()`, `info()`, and `describe()`.
- Identify missing values across every column.
- Handle missing data systematically (`Age`, `Fare`, `Embarked`, `Cabin`).
- Encode categorical features (`Sex`, `Embarked`) into machine-readable numerical formats.
- Visualize passenger age distributions before and after median imputation.
- Export reproducible cleaned datasets for downstream modeling.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn

## Project Structure

```text
Titanic_ML_Project/
├── data/
│   └── train.csv                  # Raw Kaggle Titanic dataset (preserved unchanged)
├── notebooks/
│   └── Titanic_Data_Cleaning.ipynb
├── outputs/
│   ├── titanic_cleaned.csv        # Full cleaned & encoded dataset (891 x 14)
│   └── titanic_model_ready.csv    # Numeric model-ready subset (891 x 10)
├── visualizations/
│   └── age_distribution.png       # Passenger age distribution plot (300 DPI)
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup & How to Run

1. **Create and activate a virtual environment** (optional if using your global Python environment):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. **Install dependencies:**

   ```powershell
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook** from the `Titanic_ML_Project/` directory:

   ```powershell
   jupyter notebook
   ```

4. Open `notebooks/Titanic_Data_Cleaning.ipynb` and run all cells from top to bottom (**Kernel → Restart & Run All**).

## Data Cleaning & Encoding Summary

- **Missing Value Handling**:
  - `Age`: Median imputation (`28.0`)
  - `Fare`: Median imputation (`14.45`)
  - `Embarked`: Mode imputation (`'S'`)
  - `Cabin`: Missing entries filled with `"Unknown"`
- **Categorical Encoding**:
  - `Sex`: `LabelEncoder` (`female = 0`, `male = 1`)
  - `Embarked`: `OneHotEncoder` (`Embarked_C`, `Embarked_Q`, `Embarked_S` cast to `int`)
- **Exports**:
  - `outputs/titanic_cleaned.csv`: Preserves all 891 records with `Cabin` filled as `"Unknown"` and `0` missing values.
  - `outputs/titanic_model_ready.csv`: Drops identifier/text columns (`PassengerId`, `Name`, `Ticket`, `Cabin`) for direct ML model consumption.
