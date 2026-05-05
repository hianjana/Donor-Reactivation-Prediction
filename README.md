# 🎗️ Donor Reactivation Prediction — NGO Campaign (Belgium)

## Overview
This project builds a **predictive analytics solution in R** to help a Belgian NGO identify which lapsed donors are most likely to contribute a **minimum of €30** during a donor reactivation campaign.

Rather than sending campaign mailers to all lapsed donors (which is costly and inefficient), this solution scores each donor based on their historical giving behaviour — enabling the NGO to **target only the most promising donors** and maximise campaign ROI.

---

## Business Problem
> *Which lapsed donors should be targeted in the reactivation campaign, and which ones are likely to contribute at least €30?*

Sending campaign communications to every lapsed donor is expensive. The NGO needed a smarter, data-driven approach to prioritise outreach — focusing resources on donors with the highest predicted likelihood of reactivation.

---

## Solution Architecture

```
Raw Data (Donors, Gifts, Campaigns, Selections)
        ↓
Base Table Construction
        ↓
Feature Engineering (45+ predictors across time windows)
        ↓
Feature Selection (Pearson Correlation, p < 0.05)
        ↓
Model Building & Evaluation (6 models)
        ↓
Model Selection (Best AUC on validation set)
        ↓
Donor Scoring & Ranking
```

---

## Data Sources

| Dataset | Description |
|---|---|
| `donors.txt` | Donor demographics (gender, language, zip code) |
| `gifts.txt` | Historical gift amounts and dates per donor |
| `campaigns.txt` | Campaign IDs, communication IDs, and campaign dates |
| `selections.txt` | Donors selected for each campaign |
| `score.txt` | Donors to be scored for the reactivation campaign |

---

## Feature Engineering
**45+ predictors** were engineered per donor, capturing giving behaviour across multiple time horizons:

### Time Window Features (3, 5, 10, 20 years)
For each time window, the following were calculated:
- Min, Max, Sum, Mean, Median gift amount
- Count of gifts
- First and latest gift date

### Recency Features
- Same statistics calculated for the **latest 5 donations** regardless of time window

### Demographic Features
- **Region** — Belgian zip codes mapped to 11 provinces (Brussels Capital Region, Walloon Brabant, Flemish Brabant, etc.)
- **Language** — French (1) or Dutch (0), encoded as binary
- **Gender** — Male, Female, Company, Couple, Unknown, each encoded as binary variables

### Target Variable
- **1** if total donation amount ≥ €30
- **0** if total donation amount < €30

---

## Feature Selection
Pearson correlation was used to identify statistically significant predictors (p < 0.05) before model training — reducing noise and improving model generalisation.

---

## Models Built & Evaluated
Six classification models were built and compared:

| Model | Description |
|---|---|
| Logistic Regression | Standard binary logistic regression |
| Stepwise Logistic Regression | Forward stepwise variable selection |
| Probit Regression | Probit link function alternative to logistic |
| Decision Tree (rpart) | CART classification tree |
| Conditional Inference Tree (CTree) | Non-parametric tree using hypothesis testing |
| Random Forest | Ensemble of 100 decision trees |

### Evaluation Metrics
All models were evaluated across **train, test, and validation sets** using:
- **AUC (Area Under the ROC Curve)**
- **ROC Curves**
- **Lift Curves**
- **Cumulative Gains Charts**

---

## Final Model
The **Conditional Inference Tree (CTree)** was selected as the final model based on its performance on the validation set. It was used to score all donors in the reactivation campaign dataset, producing a ranked list of donors by predicted probability of contributing ≥ €30.

---

## Tech Stack
| Tool | Purpose |
|---|---|
| R | Data processing, feature engineering, modelling |
| sqldf | SQL-style data manipulation in R |
| randomForest | Random Forest modelling |
| party (CTree) | Conditional Inference Tree |
| rpart | Decision Tree |
| pROC / ROCR | ROC curves, AUC, lift curves |
| lubridate | Date handling |
| memisc | Probit modelling |

---

## 📂 Data
The input datasets used in this project are proprietary and have not been included in this repository. The data was provided by a Belgian NGO as part of an academic project at IESEG School of Management, France.

To run the code, the following files are required:

| File | Description |
|---|---|
| `donors.txt` | Donor demographics |
| `gifts.txt` | Historical gift data |
| `campaigns.txt` | Campaign details |
| `selections.txt` | Donor-campaign selections |
| `score.txt` | Donors to be scored |

---

## Project Structure
```
├── Reactivation_Campaign.R     # Full pipeline: base table, feature engineering, modelling & scoring
└── README.md
```

---

## Key Insight
> Donors with consistent small gifts over many years are often more reliable reactivation candidates than those with a single large historical gift. By engineering features across multiple time windows (3, 5, 10, 20 years) and the most recent 5 donations, the model captures both **long-term loyalty** and **recent engagement** — two of the strongest predictors of reactivation.

---

## Context
This project was completed as part of the **MSc in Big Data Analytics for Business** at IESEG School of Management, Lille, France (2016–2017).
