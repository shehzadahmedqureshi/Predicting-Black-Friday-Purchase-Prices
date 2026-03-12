## Predicting Black Friday Purchase Prices

This repository contains a supervised machine learning project based on the Analytics Vidhya Black Friday Data Hack. The goal is to **predict purchase prices for different products** bought by customers during a Black Friday sale using historical transaction data.

### Project Overview

- **Problem type**: Regression (predicting a continuous `Purchase` amount)
- **Primary file**: `black_friday.ipynb`
- **Key features**: `User_ID`, `Product_ID`, `Gender`, `Age`, `Occupation`, `City_Category`, `Stay_In_Current_City_Years`, `Marital_Status`, `Product_Category_1/2/3`, and others provided by the competition dataset.
- **Target variable**: `Purchase`

The notebook walks through:

- **Exploratory data analysis (EDA)** of customer and product behavior
- **Data cleaning and preprocessing** (handling missing values, encoding categoricals, etc.)
- **Feature engineering** for better model performance
- **Model training and evaluation** using supervised learning algorithms

### Requirements

You will need a recent Python 3 environment with Jupyter installed. Typical libraries used in this type of project include:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

You can install a basic environment with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Getting Started

1. **Clone or download** this project to your local machine.
2. Ensure the **Black Friday dataset** from the Analytics Vidhya competition is available in the same directory as the notebook (or adjust the data path inside the notebook).
3. Start Jupyter:

```bash
jupyter notebook
```

4. Open `black_friday.ipynb` and run the cells in order.

### Project Structure

- `black_friday.ipynb` – Main notebook containing EDA, preprocessing, modeling, and results.
- `README.md` – Project overview and usage instructions.

### Notes

- This project is intended for **educational and exploratory purposes**, reproducing and extending the Analytics Vidhya Black Friday regression challenge.
- Feel free to modify the notebook to try different models, tuning strategies, or visualizations.

