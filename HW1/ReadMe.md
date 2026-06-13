# Global Inflation Analysis: Historical Crises and Regional Deep-Dives

**Author:** Parham Moshashaei  
**Student ID:** 402111389

## Overview

This repository contains a comprehensive Exploratory Data Analysis (EDA) of global inflation trends. The project analyzes the World Bank inflation dataset to uncover historical macroeconomic shifts, regional discrepancies, and the underlying mathematical patterns of economic crises.

## Key Features & Analysis Sections

1. **Data Processing & Cleaning:**
   Functions to load, clean, and standardize wide-format World Bank CSV data into usable structures, including handling missing values and scaling metrics.
2. **Local vs. Global Comparisons:**
   A detailed visual comparison of Iran's historical inflation rates against the global average, exploring the impact of currency devaluation and monetary supply expansion (based on $M \cdot V = P \cdot Y$).

3. **Regional Interactive Visualizations:**
   Using Plotly, the notebook maps regional inflation behaviors among neighboring countries (Iran, Saudi Arabia, Turkey), contrasting different monetary policies (e.g., currency pegs vs. unorthodox interest rate policies).

4. **Historical Case Studies:**
   - **Post-Soviet Economic Transition (1991-2000):** Analysis of the hyperinflationary spikes (often exceeding $1000\%$) caused by price liberalization and supply chain collapse following the dissolution of the Soviet Union.
   - **Latin American Debt Crisis (1980-1995):** Investigation of the "Lost Decade" and the systemic hyperinflation triggered by external debt burdens and the "Volcker Shock."

5. **Feature Engineering & Machine Learning:**
   - **Transformations:** Creation of historical lag variables, rolling averages ($3$-year), and categorical risk bins.
   - **Mutual Information Regression:** Identifying that past inflation (e.g., $Log\_Inflation$) is the strongest predictor of near-future inflation.
   - **Dimensionality Reduction (PCA):** Compressing engineered features to visualize how stable economies cluster tightly while hyperinflationary regimes fan out with high variance.

## Technologies Used

- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`, `plotly`
- **Machine Learning & Stats:** `scikit-learn` (`StandardScaler`, `mutual_info_regression`, `PCA`)
- **Web Scraping (Optional):** `requests`, `BeautifulSoup`

## How to Run

1. Ensure all dependencies are installed (`pip install pandas numpy matplotlib seaborn plotly scikit-learn beautifulsoup4 requests`).
2. Download the World Bank inflation dataset (`API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_287.csv`) and place it in the same directory as the notebook.
3. Run the Jupyter Notebook sequentially to generate the interactive charts and ML outputs.
