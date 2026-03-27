# NYC Airbnb Price Intelligence
### Predictive Analytics, Machine Learning & Market Segmentation

![R](https://img.shields.io/badge/R-4.5-276DC3?style=flat&logo=r&logoColor=white)
![ML](https://img.shields.io/badge/Models-LR%20%7C%20RF%20%7C%20XGBoost%20%7C%20ANN-brightgreen?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat)
![Dataset](https://img.shields.io/badge/Dataset-38%2C199%20listings-orange?style=flat)

---

## Overview

This project builds an end-to-end machine learning pipeline to predict Airbnb listing prices across New York City's five boroughs. The goal is to answer a real business question: **what factors drive Airbnb pricing in NYC, and can we build a model accurate enough to power a pricing recommendation system?**

Beyond prediction, the project segments the market into distinct tiers (Budget, Standard, Premium, Luxury) using K-Means clustering — giving hosts a clearer picture of where their listing competes and how to position it.

---

## Business Questions Answered

- What are the strongest drivers of Airbnb listing price in NYC?
- Which boroughs and neighbourhoods command the highest prices?
- How does room type and availability rate affect pricing?
- Which ML model best predicts listing price — and why?
- What market segment does a given listing belong to?

---

## Dataset

| Property | Value |
|---|---|
| Source | [Inside Airbnb](http://insideairbnb.com/) |
| Total Listings | 38,199 |
| Listings with Price | 23,634 |
| Boroughs | Manhattan, Brooklyn, Queens, Bronx, Staten Island |
| Neighbourhoods | 225 |
| Price Range | $8 — $100,000/night |
| Key Features | neighbourhood, room type, price, availability, reviews, host info, coordinates |

---

## Project Structure

```
airbnb-data-analytics/
├── NYC_Airbnb_Analysis.Rmd     # Full R Markdown source
├── NYC_Airbnb_Analysis.html    # Rendered report (open in browser)
└── listings nyc.csv            # Raw dataset
```

---

## Methodology

### 1. Data Cleaning & Transformation
- Strategic missing value handling — filled zero-review listings instead of dropping rows
- Outlier capping at 1st and 99th percentile for EDA
- Log-transformation of price target for stable model training

### 2. Feature Engineering
| Feature | Description |
|---|---|
| `log_price` | Log-transformed target to handle right skew |
| `availability_rate` | Fraction of year the listing is available |
| `days_since_review` | Proxy for listing recency and activity |
| `has_reviews` | Binary flag — zero-review listings behave differently |
| `is_commercial_host` | Flags professional operators with multiple listings |

### 3. Exploratory Data Analysis
- Ridge plot price distributions by borough
- Geographic price scatter map (lat/long)
- Top 15 most expensive neighbourhoods
- Room type mix and pricing by borough
- Availability vs price by borough (faceted)
- Full feature correlation matrix

### 4. Machine Learning Models

| Model | Purpose |
|---|---|
| Linear Regression | Interpretable baseline |
| Random Forest | Non-linear patterns, OOB validation |
| XGBoost | Production-grade, early stopping |
| Neural Network (ANN) | 2-layer feedforward, tanh activation |

All models evaluated on a held-out 20% test set using RMSE, MAE, and R².

### 5. Market Segmentation
K-Means clustering (k=4) segments listings into **Budget, Standard, Premium, and Luxury** tiers based on price, availability, review volume, and minimum nights. Elbow method used to select optimal k.

---

## Key Findings

- **Location is the #1 price driver** — latitude and longitude ranked as top features in both Random Forest and XGBoost
- **Room type matters more than review count** — upgrading from private room to entire apartment has a larger price impact than accumulating reviews
- **Manhattan median price is 2x the Bronx** — borough alone explains a significant portion of price variance
- **High availability often signals underpricing** — Premium/Luxury listings book out faster (lower availability rate)
- **XGBoost outperforms all other models** on this dataset size and is the recommended model for a production pricing API

---

## Model Results

| Model | RMSE ($) | MAE ($) | R² |
|---|---|---|---|
| Linear Regression | — | — | — |
| Random Forest | — | — | — |
| **XGBoost** | **best** | **best** | **best** |
| Neural Network | — | — | — |

> Exact values are in the rendered report — results vary slightly by run due to sampling.

---

## Tech Stack

| Tool | Usage |
|---|---|
| R 4.5 | Core analysis language |
| tidyverse | Data manipulation and visualization |
| ggplot2 + ggridges | Advanced visualizations |
| corrplot | Correlation heatmap |
| randomForest | Random Forest model |
| xgboost | Gradient Boosted Trees |
| neuralnet | Artificial Neural Network |
| caret | Train/test splitting |
| kableExtra | Formatted report tables |
| cluster + factoextra | K-Means segmentation |
| R Markdown | Reproducible report |

---

## How to Run

1. Clone the repo
```bash
git clone https://github.com/lokesh-kaluvala/airbnb-data-analytics.git
```

2. Open `NYC_Airbnb_Analysis.Rmd` in RStudio

3. Install required packages (first run only)
```r
install.packages(c("tidyverse", "corrplot", "randomForest", "xgboost",
                   "caret", "neuralnet", "ggridges", "kableExtra",
                   "cluster", "factoextra", "gridExtra", "scales"))
```

4. Update the CSV path in the `load-data` chunk to your local path, then click **Knit**

---

## Author

**Lokesh Kaluvala**
Data Analyst & ML Practitioner
[LinkedIn](https://www.linkedin.com/in/lokesh-kaluvala) · [GitHub](https://github.com/lokesh-kaluvala)
