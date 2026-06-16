# **D2C Customer Churn Intelligence & Retention Analysis**

## **Project Overview**

This project focuses on analyzing customer churn behaviour for a D2C personal-care brand using transactional, behavioural, engagement, and support-interaction datasets.

The objective of this phase is to:

* evaluate raw data quality,  
* perform exploratory data analysis (EDA),  
* identify churn-related behavioural patterns,  
* generate business hypotheses,  
* support future predictive modeling and retention strategy development.

---

# **Datasets Used**

The project includes the following datasets:

| Dataset | Description |
| ----- | ----- |
| customers.csv | Customer demographic and profile information |
| orders.csv | Customer transaction and order history |
| support\_tickets.csv | Customer support interaction records |
| web\_events\_snapshot.csv | Web and app engagement activity |
| intervention\_history.csv | Campaign and intervention history |
| churn\_labels.csv | Churn target labels |
| rfm\_modeling\_snapshot.csv | Aggregated customer-level modeling dataset |

---

# **Project Tasks Completed**

## **1\. Data Quality Assessment**

Performed:

* missing value analysis,  
* duplicate detection,  
* invalid-value checks,  
* outlier analysis,  
* join-key validation,  
* date consistency checks,  
* leakage-risk assessment.

Output:

* `data_quality_report.md`

---

## **2\. Exploratory Data Analysis (EDA)**

EDA was conducted on:

* customer demographics,  
* acquisition channels,  
* purchase behaviour,  
* monetary behaviour,  
* support-ticket activity,  
* return/refund behaviour,  
* web/app engagement,  
* campaign interactions,  
* churn distribution.

---

## **3\. Churn-Risk Hypotheses**

The following churn-risk hypotheses were evaluated using charts and business interpretation:

1. Low engagement increases churn risk  
2. Frequent support complaints increase churn risk  
3. High return rates increase churn risk  
4. Low purchase frequency increases churn risk  
5. Acquisition channel impacts churn behaviour

---

# **Key Insights**

* Customers with low engagement activity showed higher churn probability.  
* High return-rate customers demonstrated increased churn tendency.  
* Frequent support interactions were associated with dissatisfaction and churn.  
* Purchase inactivity emerged as a strong churn indicator.  
* Certain acquisition channels generated higher-risk customer segments.

---

# **Technologies Used**

* Python  
* Pandas  
* NumPy  
* Matplotlib  
* Seaborn  
* Scikit-learn  
* Jupyter Notebook

---

# **Project Structure**

project/  
│  
├── data/  
├── notebooks/  
│   └── 01\_data\_quality\_and\_eda.ipynb  
│  
├── reports/  
│   └── data\_quality\_report.md  
│  
├── requirements.txt  
└── README.md

---

# **How to Run**

## **Install Dependencies**

pip install \-r requirements.txt

## **Launch Notebook**

jupyter notebook

Open:

01\_data\_quality\_and\_eda.ipynb

---

# **Future Work**

Next phases of the project will include:

* feature engineering,  
* churn prediction modeling,  
* model evaluation,  
* retention recommendation engine,  
* API deployment,  
* dashboard development.

---

# **Business Goal**

The ultimate goal of this project is to help the company:

* proactively identify churn-risk customers,  
* improve retention strategies,  
* optimize campaign targeting,  
* reduce customer attrition,  
* improve long-term customer value.
