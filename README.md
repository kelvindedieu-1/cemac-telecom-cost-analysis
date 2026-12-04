# Cost of Living & Telecommunications Access in the CEMAC Region (2010–2024)

A comparative exploratory data analysis examining macroeconomic stability (GDP per capita, consumer price inflation) and digital adoption (internet and mobile cellular penetration) across the six member states of the **Economic and Monetary Community of Central Africa (CEMAC)**: **Republic of the Congo, Cameroon, Gabon, Equatorial Guinea, Central African Republic, and Chad**.

## Key Insights
- **Digital Acceleration in Congo-Brazzaville:** Internet penetration in the Republic of the Congo grew more than fivefold between 2017 (~8.7%) and 2024 (>47%), reaching 3rd place in CEMAC.
- **Price Stability:** During 2019–2023, the Republic of the Congo recorded the 2nd lowest average inflation (~2.6%) in the monetary union, staying within the CEMAC 3% convergence criterion.
- **Infrastructure Over Income Alone ($r = 0.39$):** Pearson correlation across 2010–2024 shows only a moderate link between GDP per capita and internet usage, highlighting the decisive role of telecom infrastructure rollout over pure income levels.

## Visualizations
### 1. Internet Adoption Trajectory (2010–2024)
![Internet Penetration Trends](images/01_cemac_internet_trends.png)

### 2. Purchasing Power vs. Inflation (2019–2023)
![GDP vs Inflation](images/02_cemac_gdp_vs_inflation.png)

### 3. Income vs. Digital Access Correlation
![Correlation Plot](images/03_cemac_gdp_vs_internet_correlation.png)

## Repository Structure
- `cemac_telecom_cost_analysis.ipynb`: Full Jupyter Notebook with data extraction, cleaning, interpolation, and visualizations.
- `data/`: Raw and cleaned World Bank datasets (`CSV`).
- `images/`: High-resolution charts generated via Matplotlib and Seaborn.

## Tech Stack
- **Python 3** (`pandas`, `numpy`, `matplotlib`, `seaborn`, `wbdata`)
- **Data Source:** World Bank Open Data API (2010–2024)