<div align="center">

<img src="assets/project-banner.png" alt="Dark blue retail analytics banner with data visualizations" width="100%">

# UK Retail Sales Analysis
### RFM Customer Segmentation & Churn Prediction

**Turning retail transactions into customer intelligence and retention opportunities.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)](https://seaborn.pydata.org/)
[![Status](https://img.shields.io/badge/Project%20Status-In%20Development-blue)](https://www.repostatus.org/)

[Explore the notebook](UK_Sales_RFM_Churn.ipynb) · [Report an issue](../../issues) · [View repository](.)

</div>

---

## Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [Dataset Overview](#-dataset-overview)
- [Technology Stack](#-technology-stack)
- [Analytical Workflow](#-analytical-workflow)
- [RFM Customer Segmentation](#-rfm-customer-segmentation)
- [Churn Prediction](#-churn-prediction)
- [Model Evaluation](#-model-evaluation)
- [Key Findings](#-key-findings)
- [Business Recommendations](#-business-recommendations)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [How to Run](#-how-to-run)
- [Limitations and Future Improvements](#-limitations-and-future-improvements)
- [Author](#-author)

---

## 📌 Project Overview

This project explores UK retail transaction data to understand customer purchasing behaviour, identify valuable customer groups, and estimate customer churn risk.

The analysis combines **RFM (Recency, Frequency, Monetary) segmentation** with a **Logistic Regression classification model**. The objective is to move from transaction-level records to customer-level insights that can support retention planning and more focused marketing decisions.

The project follows an end-to-end analytical workflow:

1. Prepare and clean transaction data.
2. Explore sales and customer purchasing patterns.
3. Calculate RFM metrics and assign customer segments.
4. Define customer churn using an inactivity threshold.
5. Train a classification model using customer-level behavioural features.
6. Evaluate model performance and translate the output into customer risk categories.
7. Formulate business recommendations.

> **Project focus:** descriptive customer segmentation and predictive churn-risk modelling. The model estimates risk from the selected historical features; it does not establish that a marketing intervention will prevent churn.

## 🎯 Business Problem

Retailers need to understand not only what they sell, but also **who their customers are, how recently they purchased, how frequently they return, and how much they spend**.

Without customer-level analysis, businesses may rely on broad campaigns that treat every customer in the same way. This can lead to missed retention opportunities and inefficient marketing spend.

This project addresses four practical questions:

- Which customers are most valuable based on their purchasing history?
- Which customers appear to be disengaging?
- Can historical purchase behaviour help distinguish churned and non-churned customers?
- How can customer groups be translated into targeted retention actions?

## 🎯 Project Objectives

- Analyse transaction and customer purchasing behaviour.
- Identify high-value customers using RFM metrics.
- Group customers into interpretable segments.
- Define an operational churn label using a 120-day inactivity threshold.
- Build a Logistic Regression model for churn classification.
- Evaluate the model using classification metrics and ROC-AUC analysis.
- Convert analytical findings into practical retention recommendations.

## 🗂️ Dataset Overview

The project uses a UK retail transaction dataset containing invoice-level purchase records.

The repository's project analysis reports **541,909 original transaction rows** before the documented cleaning process.

| Field | Description |
|---|---|
| Invoice Number | Identifier for a sales invoice |
| Product Details | Product description recorded for the transaction |
| Quantity Purchased | Number of units in the transaction line |
| Unit Price | Price per unit |
| Invoice Date | Date and time of the transaction |
| Customer ID | Customer identifier |

### Data preparation

The notebook documents the following cleaning steps:

- Remove records without a Customer ID.
- Remove duplicate transactions.
- Filter invalid records, including negative quantity or price values.
- Convert date fields into a datetime format.
- Prepare customer-level data for RFM calculations and modelling.

**Data note:** the raw dataset is not listed among the files currently shown in this repository. Make sure you have the dataset locally and follow any applicable source, licensing, and redistribution conditions before sharing it.

## 🧰 Technology Stack

| Tool / Library | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data cleaning, transformation, and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Logistic Regression and model evaluation |
| Jupyter Notebook | Exploratory analysis and documentation |

## 🔄 Analytical Workflow

```mermaid
flowchart TD
    A["Retail Transaction Data"] --> B["Data Cleaning & Preparation"]
    B --> C["Exploratory Data Analysis"]
    C --> D["Customer-Level Aggregation"]
    D --> E["RFM Metric Calculation"]
    E --> F["Customer Segmentation"]
    D --> G["Churn Label Definition"]
    G --> H["Feature Preparation"]
    H --> I["Logistic Regression"]
    I --> J["Model Evaluation"]
    J --> K["Customer Churn-Risk Groups"]
    F --> L["Business Insights"]
    K --> L
    L --> M["Retention Recommendations"]
```

### 1. Data cleaning and preparation

The transaction data is checked for missing customer identifiers, duplicate rows, invalid quantity and price values, and date-format consistency. These steps help establish a consistent basis for customer-level analysis.

### 2. Exploratory Data Analysis

The exploratory analysis examines:

- Revenue distribution.
- Customer purchasing behaviour.
- Transaction patterns.
- Differences in customer activity and spending.

### 3. Customer-level feature engineering

Transaction records are aggregated to customer level so that purchasing behaviour can be analysed consistently. The resulting customer-level metrics form the basis of RFM segmentation and churn modelling.

## 👥 RFM Customer Segmentation

RFM is a customer analytics framework that scores customers using three behavioural dimensions.

| Metric | Meaning | Business interpretation |
|---|---|---|
| **Recency (R)** | Days since the customer's most recent purchase | How recently the customer purchased |
| **Frequency (F)** | Number of transactions / purchases | How often the customer purchases |
| **Monetary (M)** | Total customer spending | How much the customer spends |

Each metric is scored on a **1–5 scale**. The scores are then used to classify customers into interpretable groups.

### Customer segments

The project includes segment categories such as:

| Segment | Interpretation | Potential business focus |
|---|---|---|
| Champions | Strong recent, frequent, and valuable purchasing behaviour | Reward and retain |
| Loyal Customers | Repeat customers with established purchasing behaviour | Strengthen loyalty |
| At Risk Customers | Previously engaged customers showing signs of inactivity | Re-engage |
| Lost Customers | Customers with prolonged inactivity | Test win-back campaigns |

> Segment names are business labels. The exact scoring rules and segment assignment logic should be interpreted from the implementation in the notebook.

## 🤖 Churn Prediction

### Churn definition

For this project, a customer is labelled as **churned when they have been inactive for 120 days or more**, based on the project's selected reference date.

This is an operational definition for the analysis. In a production setting, the inactivity threshold should be validated against the retailer's normal purchase cycle and business context.

### Model

**Algorithm:** Logistic Regression

The notebook documents the following customer-level input features:

- **Frequency**
- **Monetary**

Recency is used to define the churn label and is excluded from the model features, as documented in the project, to avoid directly using the label-defining variable as a predictor.

### Why Logistic Regression?

- Provides a baseline binary classification approach.
- Produces probability estimates that can be converted into risk bands.
- Is relatively interpretable compared with more complex models.
- Provides a useful benchmark for future model improvements.

### Churn-risk interpretation

The model's predicted probabilities are used to group customers into risk categories. These categories can help prioritize customer outreach, but probability bands should be calibrated and validated before being used for operational decisions.

## 📉 Model Evaluation

The project evaluates the classifier using classification metrics and ROC curve / AUC analysis.

Evaluation should consider more than accuracy, especially when churn and non-churn classes are imbalanced:

- **Precision:** among customers predicted as churned, how many are actually labelled churned?
- **Recall:** among customers labelled churned, how many did the model identify?
- **F1-score:** harmonic mean of precision and recall.
- **ROC-AUC:** how well the model ranks positive cases above negative cases across classification thresholds.
- **Confusion matrix:** counts of true positives, true negatives, false positives, and false negatives.

The notebook contains the model evaluation. Numeric performance values are intentionally not reproduced here until they have been checked against the final executed notebook outputs.

## 💡 Key Findings

The current analysis highlights the following behavioural patterns:

- Customer value is not evenly distributed, making customer segmentation useful for prioritizing retention effort.
- Customers with low purchase activity are more likely to fall into higher churn-risk groups.
- Purchase frequency is an important behavioural signal in the Logistic Regression model.
- Monetary value also contributes to the model's churn-risk assessment.
- RFM segments provide a practical way to tailor engagement instead of treating all customers identically.

## 📣 Business Recommendations

| Customer group | Suggested action | Intended outcome |
|---|---|---|
| Champions | Loyalty rewards, early access, and premium experiences | Protect high-value relationships |
| Loyal Customers | Relevant cross-sell campaigns and loyalty benefits | Increase repeat purchasing |
| At Risk Customers | Personalized reminders and targeted re-engagement | Encourage another purchase |
| High churn-risk customers | Carefully tested win-back offers and follow-up campaigns | Recover potentially lost customers |
| Lost Customers | Low-cost reactivation tests; suppress unresponsive contacts where appropriate | Avoid inefficient campaign spend |

**Measurement matters:** campaign success should be evaluated through measurable outcomes such as reactivation rate, repeat purchase rate, incremental revenue, and campaign cost. Where possible, use a control group to estimate incremental impact.

## 📁 Repository Structure

```text
uk-retail-rfm-churn/
│
├── assets/
│   ├── project-banner.png
│   └── charts/                 # Add exported notebook visualizations
│
├── UK_Sales_RFM_Churn.ipynb    # Main analysis notebook
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
└── .gitignore                  # Git exclusions
```

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- pip
- Jupyter Notebook or JupyterLab
- The retail dataset used by the notebook

### 1. Clone the repository

```bash
git clone https://github.com/MurtazaHussain72/uk-retail-rfm-churn.git
cd uk-retail-rfm-churn
```

### 2. Create and activate a virtual environment (recommended)

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `UK_Sales_RFM_Churn.ipynb` and run the notebook cells in order.

> **Dataset setup:** place the dataset where the notebook expects it, or update the notebook's data-loading path to match your local file location. Do not commit private, restricted, or unlicensed data to the repository.

## ▶️ How to Run

1. Clone the repository.
2. Install the dependencies.
3. Obtain the dataset from its legitimate source.
4. Configure the dataset path in the notebook if required.
5. Open the notebook in Jupyter.
6. Run the cells from top to bottom.
7. Review the generated analysis, RFM segments, churn model, and evaluation outputs.

## ⚠️ Limitations and Future Improvements

This project is an analytical portfolio project and should not be treated as a production churn system without further validation.

Potential next steps:

- Use a time-based train/test split to better reflect future prediction.
- Validate the 120-day churn definition against actual repeat-purchase cycles.
- Evaluate class imbalance and compare suitable resampling or class-weighting strategies.
- Tune the classification threshold based on retention campaign costs.
- Add probability calibration and explainability analysis.
- Compare Logistic Regression with tree-based models.
- Add customer-level segment and churn-risk visualizations.
- Test retention strategies with controlled experiments.
- Make the data-loading process configurable and document the exact dataset source.

## 👨‍💻 Author

**Murtaza Hussain**

Aspiring Data Analyst | Python · SQL · Power BI · Tableau · Excel

- GitHub: [@MurtazaHussain72](https://github.com/MurtazaHussain72)
- Project: [UK Retail RFM & Churn Analysis](https://github.com/MurtazaHussain72/uk-retail-rfm-churn)

---

<div align="center">

**If you find this project useful, consider giving the repository a ⭐**

Made with Python and curiosity about customer behaviour.

</div>
