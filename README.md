# Churn_analysis-python-sql-
# Customer Churn Analysis using Python and SQLite

## 1. Project Overview
This project analyzes subscription customer data to measure churn, find the customer segments that leave most often, and suggest ways to retain them. Data is loaded from a SQLite database, then cleaned, merged, analyzed and visualized in Python.

## 2. Business Problem
Losing subscribers reduces recurring revenue. The business needs to know how many customers are leaving, which segments are most affected and which warning signs appear before cancellation.

## 3. Project Objectives
- Measure churn and retention.
- Compare churn across plans, acquisition types and states.
- Examine the link between support escalations and churn.
- Estimate the monthly revenue lost to churn.
- Group customers into low, medium and high churn risk.


## 4. Dataset Description
Source: `customer_churn.db` (SQLite), covering 21 customers in three tables.

| Table | Rows | Contents |
|---|---|---|
| `db_customer` | 21 | Customer ID, name, country, state, gender, date of birth |
| `db_subscription` | 21 | Start, renewal and cancellation dates, acquisition type, plan, contract, cancellation reason, monthly charges, CLTV, churn score |
| `db_support` | 9 | Complaint date, escalation flag, CSAT score (7 unique customers) |

The tables are joined on `customerid`.

## 5. Tools and Technologies Used
- **Python:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Database:** SQLite (`sqlite3`)
- **Environment:** Jupyter Notebook

## 6. Key KPIs
| KPI | Value |
|---|---|
| Churn rate | 28.57% (6 of 21) |
| Retention rate | 71.43% |
| Average monthly charge per customer (ARPU) | 18.85 |
| Monthly revenue lost to churn | 73.94 |
| Escalation rate (latest complaint per customer) | 19.05% |
| Average complaints per customer | 0.43 |
| Average tenure* | 1,609 days |
\*Tenure of active customers is counted up to the day the notebook is run, so this value changes over time.

## 7. Business Questions
1. What share of customers have churned?
2. Which plan type has the highest churn?
3. Which states and acquisition types show the most churn?
4. How much monthly revenue has been lost?
5. Are escalations associated with churn?
6. How does churn change month by month?

## 8. Data Cleaning and Transformation
- Renamed `name` to `customer_name`.
- Dropped unused columns: `interests`, `pincode`, `col_1`, `comment`.
- Converted date columns to datetime.
- Standardized gender values (`Men` to `Male`, `Women` to `Female`).
- Filled 3 missing countries using a state-to-country mapping.
- Added `complaint_count`, then kept one (latest) complaint record per customer. This fixed duplicated rows after the join (23 rows back to 21).
- Engineered `churn_flag` (cancellation reason present), `tenure_days` and `churn_risk` (low: below 50, medium: 50–69, high: 70 and above).
  
- # 9. Key Business Insights
- **Basic plan churns most:** 60% (3 of 5), compared with 22.22% for Standard (2 of 9) and 14.29% for Premium (1 of 7).
- **Referral customers churn most:** 83.33% (5 of 6), compared with 16.67% for Paid (1 of 6) and 0% for Organic (0 of 9).
- **Escalations go with churn:** all 4 customers whose latest complaint was escalated have churned (correlation 0.77).
- **Revenue impact:** churned customers account for 73.94 in monthly charges, about 18.7% of the 395.79 billed across all 21 customers.
- **State differences:** Karnataka (2 of 2) and Meghalaya (2 of 3) show the highest rates, but these groups are very small.
- - **Timing:** the 6 cancellations fall in 2024, with the most (2) in September.
- Encoded categories in a meaningful order for the correlation heatmap.
- ## 10. Business Recommendations
- Review what Basic plan users are missing, and test an upgrade offer or added features.
- Investigate the referral programme: check expectations set at sign-up and follow up early with referred customers.
- Treat every escalation as a retention alert, with a named owner and a follow-up after resolution.
- Contact customers with a high churn score before their renewal date.
- Record cancellation reasons consistently and collect more data before large decisions.

## 11. Dashboard Overview
The project presents its visuals inside the notebook rather than in a separate interactive dashboard:

- Monthly churn trend (line chart)
- Churn rate by plan type and by state (bar charts)
- Correlation heatmaps
- ## 12. How to Run
1. Clone this repository.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn notebook`
3. Place `customer_churn.db` in your `Downloads` folder, which is where the notebook looks for it.
4. Run `churn_analysis.ipynb`.

- Pair plot of encoded features
- Monthly charges by plan, gender and churn risk (categorical plot)
- Pivot tables of churn, customers and charges by plan
- ## 13. Conclusion
The analysis shows a 28.57% churn rate, concentrated among Basic plan users, referred customers and customers with escalated complaints.
- **Timing:** the 6 cancellations fall in 2024, with the most (2) in September.
- Encoded categories in a meaningful order for the correlation heatmap.

## author :
github(https://github.com/khushisinghggn2004-eng) linkedin [https://www.linkedin.com/in/khushi-singh-4295b9426/] email[khushisinghggn2004@gmail.com]
