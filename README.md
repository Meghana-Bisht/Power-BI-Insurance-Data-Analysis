# Prism Insurance - Customer & Claims Analysis Dashboard


#### Problem Statement
This dashboard helps **Prism Insurance Pvt. Ltd.** understand its operational efficiency and customer sentiment. By analysing **Total Premium Amount (5.98M)** against **Total Claim Amount (16.91M)**, the company can evaluate its financial health across different policy types. The dashboard identifies bottlenecks in the claims process (with **4.4K rejected claims**) and tracks customer satisfaction through sentiment scoring, allowing the leadership to improve service areas like billing and claim approval times.

#### Overall Inferences
*   **Financial Gap:** Total Coverage Amount stands at **600.55M**, while the current Total Premium is significantly lower at **5.98M**.
*   **Leading Policy:** **Travel Insurance** is the highest revenue generator, contributing **2.5M** in premium.
*   **Claim Bottleneck:** Only **3.4K claims** have been settled, compared to **4.4K rejected** and **2.3K pending**, suggesting a need for more transparent policy terms.
*   **Customer Health:** **83.6%** of the customer base is currently **Active**, though sentiment analysis reveals "long wait times" as a primary reason for dissatisfaction.

##### Steps followed 
*   **Step 1:** Load data from the provided insurance CSV and PDF sources into Power BI Desktop.
*   **Step 2:** Use the Power Query Editor to check "column distribution" and "column quality". Ensure that fields like `ClaimAmount` and `PremiumAmount` do not have errors.
*   **Step 3:** Perform **Data Cleaning** on the `ClaimAmount` column. For certain records (like C3058), the amount is 0.00; these were verified as valid "No Claim" records rather than missing data.
*   **Step 4:** Select a professional dark theme for the report view to match the corporate branding of **Prism Insurance**.
*   **Step 5:** Add **Visual Filters (Slicers)** for `PolicyNumber`, `ClaimNumber`, and `CustomerID` to allow deep-dives into individual records.
*   **Step 6:** Create **KPI Cards** to represent high-level financial metrics:
    *   Total Premium Amount (5.98M)
    *   Total Claim Amount (16.91M)
    *   Total Coverage Amount (600.55M)
*   **Step 7:** Add a **Bar Chart** to represent **Premium Amount by PolicyType** (Travel, Health, Auto, Life, Home).
*   **Step 8:** Add a **Funnel or Column Chart** for **Number of Claims by Claim Status** (Rejected, Settled, Pending).
*   **Step 9:** Create a **Donut Chart** to visualize the **Active vs. Inactive Status** of customers.
*   **Step 10:** Incorporate **Sentiment Analysis** visuals:
    *   A **Word Cloud** or **Bar Chart** showing "Count of Customers by Feedback" (Excellent, Good, Needs Improvement).
    *   A table displaying `Customer Name`, `Feedback`, and `Sentiment Score`.
*   **Step 11:** Insert the company logo and name (**PRISM INSURANCE PVT. LTD.**) using text boxes and shapes.

#### Column Creation & DAX Expressions
**1. Calculated Column: Age Grouping**
Used to categorize customers for the "Claim Amount by Age Group" visual.
```dax
Age Group = 
SWITCH(
    TRUE(),
    'Insurance'[Age] <= 30, "Young Adult",
    'Insurance'[Age] <= 60, "Adult",
    "Elder"
)
```

**2. New Measure: Total Count of Customers**
Used in card visuals to track the total reach.
```dax
Total Customers = COUNT('Insurance'[CustomerID])
```


#### Snapshot of Dashboard

[PowerBi - Insurance Data Analysis.pdf](https://github.com/user-attachments/files/30493273/PowerBi.-.Insurance.Data.Analysis.pdf)

#### Insights
Following inferences can be drawn from the dashboard:

##### Financial Performance
*   **Adults** account for the highest claim volume at **8.6M**, followed by **Young Adults** at **6.4M**.
*   **Travel Insurance** has the highest unsettled claim risk, with **107.3M** currently in "Rejected" status.

##### Customer Sentiment
*   **High Satisfaction:** Customers like **Joshua Green** (0.95 score) value "great coverage options."
*   **Improvement Areas:** **Amanda Scott** (0.3 score) noted that "Policy rates increased without notice," indicating a need for better billing communication.
*   **Service Issues:** Multiple feedbacks highlight "Long wait times on the phone" (e.g., Robert Anderson, 0.475 score).

##### Demographics
*   The gender distribution is nearly equal, with **5,003 Males** and **5,001 Females**.
*   **83.6%** of policies are **Active**, showing high customer retention despite service complaints.
