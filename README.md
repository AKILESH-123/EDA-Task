# World Happiness Report 2024 — Data Analysis & Prediction

![Python](https://img.shields.io/badge/Python-3.13%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Linear%20Algebra-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

An end-to-end exploratory data analysis, statistical study, linear algebra/calculus demonstration, and predictive modeling project on the **World Happiness Report 2024** dataset.

---

## Project Highlights

- **Dataset:** `World-happiness-report-2024.csv` — **143 countries**, **10 regions**, **12 columns**, **0 duplicate rows**.
- **Missing Data:** 3 countries (*Bahrain*, *Tajikistan*, *State of Palestine*) have valid happiness scores but missing factor breakdowns; they are retained for score-level analysis and excluded only where factor values are required.
- **Core Analysis:** Descriptive statistics, regional comparisons, SQL-style pandas queries, feature engineering, NumPy matrix operations, numerical derivative verification, and leave-one-out linear regression.
- **Model Performance:** $R^2 = \mathbf{0.795}$ with a mean absolute error (MAE) of **0.409** points.

---

## Key Metrics at a Glance

| Metric | Value |
| :--- | :---: |
| Total Countries | `143` |
| Total Regions | `10` |
| Mean Ladder Score | `5.528` |
| Median Ladder Score | `5.785` |
| Standard Deviation | `1.171` |
| Variance | `1.371` |
| Countries Below Global Mean | `44.06%` |
| GDP–Happiness Correlation ($r$) | `0.769` |
| Regression $R^2$ (Leave-One-Out) | `0.795` |
| Regression Avg Error (MAE) | `0.409` |

---

## Exploratory Data Analysis & Visualizations

### 1. Distribution of Happiness Scores
Most countries score between **4.7 and 6.4**, with a longer tail on the lower end (left-skewed distribution).

![Distribution of Happiness Scores](images/happiness_distribution.png)

### 2. Average Happiness by Region
**North America and ANZ** and **Western Europe** lead overall happiness scores, while **Sub-Saharan Africa** has the largest representation and lower average scores.

![Average Happiness by Region](images/avg_score_by_region.png)

### 3. GDP Contribution vs Happiness
Economic output shows a strong positive association with happiness ($r = 0.769$), though notable exceptions exist (e.g., *Costa Rica* scores higher than wealthier economies such as *Singapore* and *Hong Kong S.A.R. of China*).

![GDP Contribution vs Happiness](images/gdp_vs_happiness.png)

### 4. Regional Score Distribution (Boxplot)
Regional spreads vary significantly—some regions are tightly clustered, while regions like the *Middle East and North Africa* span from very low to very high scores.

![Happiness Scores by Region](images/boxplot_by_region.png)

### 5. Correlation Matrix of Happiness Factors
**Social support**, **Log GDP per capita**, and **Healthy life expectancy** show the strongest positive correlations with `Ladder score`, while **Generosity** shows only a weak link.

![Correlation Matrix](images/correlation_matrix.png)

---

## Predictive Modeling (Leave-One-Out Linear Regression)

To avoid data leakage, derived columns (`upperwhisker`, `lowerwhisker`, and `Dystopia + residual`) were excluded. Each country's score was predicted using a model trained on all *other* countries across the 6 core factors:
- `Log GDP per capita`
- `Social support`
- `Healthy life expectancy`
- `Freedom to make life choices`
- `Generosity`
- `Perceptions of corruption`

![Actual vs Predicted Happiness](images/actual_vs_predicted.png)

### Largest Model Residuals

**Happier than the factors predict (positive gaps):**

| Country | Actual Score | Predicted Score | Gap |
| :--- | :---: | :---: | :---: |
| Congo (Brazzaville) | `5.22` | `4.04` | `+1.18` |
| Guinea | `5.02` | `3.91` | `+1.12` |
| Venezuela | `5.61` | `4.58` | `+1.03` |
| Ivory Coast | `5.08` | `4.09` | `+0.99` |
| Benin | `4.38` | `3.43` | `+0.95` |

**Less happy than the factors predict (negative gaps):**

| Country | Actual Score | Predicted Score | Gap |
| :--- | :---: | :---: | :---: |
| Sri Lanka | `3.90` | `5.51` | `-1.62` |
| Botswana | `3.38` | `4.85` | `-1.47` |
| Zambia | `3.50` | `4.71` | `-1.21` |
| Cambodia | `4.34` | `5.54` | `-1.20` |
| Lebanon | `2.71` | `3.89` | `-1.19` |

---

## Conclusions & Limitations

- The six core factors explain **~79.5%** of the cross-country variation in happiness, with a typical prediction error of **~0.41** points.
- **Social support**, **GDP per capita**, and **healthy life expectancy** are the strongest correlates of national happiness; **generosity** shows the weakest association.
- Large positive and negative residuals highlight influences not captured in the table (such as economic shocks, political stability, conflict, or cultural/community resilience).
- **Limitation:** This is a **single-year snapshot (2024)**. It captures *association rather than causation* and cannot forecast future trends without multi-year panel data.

---

## Repository Structure

```text
.
├── images/
│   ├── actual_vs_predicted.png
│   ├── avg_score_by_region.png
│   ├── boxplot_by_region.png
│   ├── correlation_matrix.png
│   ├── gdp_vs_happiness.png
│   └── happiness_distribution.png
├── World-happiness-report-2024.csv
├── world_happiness_analysis.ipynb
└── README.md
```

---

## How to Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/AKILESH-123/EDA-Task.git
   cd EDA-Task
   ```
2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Launch the notebook**
   ```bash
   jupyter notebook world_happiness_analysis.ipynb
   ```
4. Click **Restart & Run All** to reproduce every output and visualization.

---

## License

This project is open source and available for educational and portfolio use.
