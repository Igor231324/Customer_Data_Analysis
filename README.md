Customer Shopping Behavior Analysis

📌 Overview
This project demonstrates an end-to-end data analytics workflow, transforming raw customer shopping data into actionable business insights. The analysis covers data ingestion and cleaning in Python, exploratory data analysis (EDA), database management and querying using SQL (PostgreSQL), interactive dashboard creation in Power BI, and the delivery of a comprehensive report and presentation.

The goal is to analyze sales trends, understand customer behavior, optimize operations, and provide data-driven recommendations to improve sales, customer satisfaction, and long-term loyalty.

📂 Dataset
Source: Kaggle – Customer Shopping Behavior Analysis

Size: 3,900 rows × 18 columns

Key Features:

Customer demographics: Customer ID, Age, Gender, Location

Purchase details: Item Purchased, Category, Purchase Amount (USD), Season, Size, Color

Shopping behavior: Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Subscription Status, Payment Method

Data Quality: Raw data contained 37 missing values in the Review Rating column. These were imputed using the median rating per product category. The Promo Code Used column was found to be identical to Discount Applied (100% match) and was dropped to avoid redundancy.

🛠️ Tools & Technologies
Programming & Analysis: Python (Pandas, NumPy, Matplotlib, Seaborn)

Database: PostgreSQL (with SQLAlchemy + psycopg2); MySQL and MS SQL Server connection code also provided

Business Intelligence: Power BI

Reporting & Presentation: Gamma (PPT), PDF report

Version Control: Git & GitHub

🚀 Project Steps
Data Loading & EDA (Python): Imported the dataset with pandas and performed initial exploration using .info(), .describe(include='all'), and .isnull().sum() to understand distributions, correlations, and anomalies.

Data Cleaning (Python):

Imputed 37 missing Review Rating values with the median rating of the corresponding product category.

Renamed columns to snake_case for readability.

Engineered new features: age_group (Young Adult, Adult, Middle-aged, Senior via quartile binning) and purchase_frequency_days (mapped frequency labels to numeric days).

Dropped the redundant promo_code_used column.

Database Integration & SQL Analysis: Loaded the cleaned data into PostgreSQL (table customer in database customer_behavior) and ran 10 SQL queries to answer key business questions (see below).

Dashboard Development (Power BI): Connected Power BI to the database and built an interactive dashboard with KPIs, filters, and visualizations.

Reporting & Presentation: Documented findings in a detailed PDF report and created a concise presentation using Gamma for stakeholder communication.

📈 Dashboard
<img width="1184" height="645" alt="image" src="https://github.com/user-attachments/assets/f11259f9-d046-4a7a-875d-0efb2b220d2e" />


Key Dashboard Features:

KPI Cards: Total Revenue, Average Order Value, Total Customers, Subscription Rate

Visualizations: Bar charts for revenue by gender/age group, line charts for purchase trends, pie/donut charts for segmentation, shipping and subscription impact

Interactivity: Slicers and filters for dynamic exploration by date, region, category, and customer segment

💡 Results & Key Insights
#	Insight
1	Female customers generate slightly higher total revenue than male customers — gender-based marketing strategies could optimize revenue streams.
2	High-value discount users: Customers who used discounts while spending above the average purchase amount represent "smart shoppers" — a strategic opportunity for exclusive premium offers.
3	Top-rated products: Blouse, Dress, and Shirt receive the highest average review ratings, indicating strong customer satisfaction.
4	Express shipping customers spend 12% more per transaction than standard shipping customers.
5	Subscribers drive disproportionate value: 68% higher spend vs. non-subscribers, 45% of total revenue, and a 78% loyalty/repeat-purchase rate.
6	Customer segmentation: ~15% Loyal (high-value), ~35% Returning (regular shoppers), ~50% New (first-time buyers).
7	Repeat buyers (>5 previous purchases) show a strong inclination toward subscription — supporting subscription-first retention strategies.
Recommendations:

Boost subscriptions: Promote exclusive benefits for subscribers to capture higher-spend, loyal customers.

Loyalty programs: Reward repeat buyers to increase retention and convert Returning → Loyal.

Targeted marketing: Focus on high-revenue segments (female customers, express-shipping users) and top-rated products.

Product positioning: Highlight top-rated products (Blouse, Dress, Shirt) in campaigns.

⚙️ How to Run
Clone the repository:

bash
git clone https://github.com/Igor231324/Customer_Data_Analysis.git
Install Python dependencies:

bash
pip install -r requirements.txt
(Includes pandas, numpy, matplotlib, seaborn, sqlalchemy, psycopg2-binary)

Run the Python scripts / notebook:

Open Customer_Shopping_Behavior_Analysis.ipynb to preprocess the dataset, perform EDA, and load data into the database.

Execute the data cleaning and feature engineering cells.

Set up the Database:

Create a database named customer_behavior in PostgreSQL.

Update the connection credentials in the notebook (username, password, host, port, database).

Run the notebook cell that loads the DataFrame into the customer table.

Execute the SQL scripts in customer_behavior_sql_queries.sql to run the 10 business queries.

Open the Dashboard:

Open the .pbix file in Power BI Desktop to view the interactive dashboard.

View the Report & Presentation:

Open Customer Shopping Behavior Analysis.pdf in /reports.

Access the Gamma presentation (Customer-Shopping-Behavior-Analysis.pptx)
