💰 **Personal Finance Analytics Dashboard**

This project simulates real-world bank transactions and demonstrates how to use Python (for cleaning & analysis) and Power BI (for dashboarding) to gain financial insights.

It is designed to look like a real data analyst project you can show on GitHub.


📂 **Project Structure**

personal-finance-analytics/
│── data/
│   ├── raw/                # messy CSVs, finance.db (raw data)
│   ├── clean/              # cleaned CSVs ready for analysis / Power BI
│
│── notebooks/
│   ├── 01_data_cleaning.ipynb   # cleaning, preprocessing
│   ├── 02_analysis.ipynb        # Python EDA & visualizations
│
│── dashboard/
│   ├── dashboard.pbix           # Power BI dashboard
│   ├── power_bi_dashboard.png   # main screenshot of dashboard
│
│── screenshots/                 # extra screenshots of dashboard
│
│── requirements.txt
│── README.md
│── .gitignore


🛠️ **Tools & Libraries**

Python: pandas, numpy, matplotlib, seaborn, sqlalchemy, jupyter

Power BI: for interactive dashboarding

📊 **Key Features**

1. Data Cleaning (Python):

Convert messy raw transactions into structured data.

Handle missing values, normalize merchants, extract date parts.

2. Exploratory Analysis (Python):

Monthly spending trends.

Day-of-week heatmaps.

Top categories & merchants.

3. Power BI Dashboard:

KPIs: Total Income, Total Expenses, Net Balance.

Monthly trend line of expenses.

Income vs Expenses bar chart.

Category & merchant breakdowns.

Heatmap: overspending by day of week.

🚀** How to Run**

1. Python (Data Cleaning & Analysis)

git clone https://github.com/salwasaleem/personal-finance-analytics.git
cd personal-finance-analytics
pip install -r requirements.txt
jupyter notebook

Run the notebooks in order:

01_data_cleaning.ipynb

02_analysis.ipynb

2. Power BI Dashboard

Open dashboard/dashboard.pbix in Power BI Desktop.

Interact with filters & visuals.



📷 **Dashboard Preview**

🌟 Why This Project Matters

This project demonstrates real analyst skills:

Cleaning & preparing real-world-style messy data.

Extracting actionable financial insights.

Creating an interactive dashboard for stakeholders.

It answers questions like:

“Am I overspending compared to last month?”

“Which category/merchant takes most of my budget?”

“What day of the week do I spend the most?”


👤 **Author**

Created by Salwa Saleem — feel free to connect with me on [LinkedIn ](https://www.linkedin.com/in/salwa-saleem-3bb988258/)🚀