About

I cleaned and explored the data in Python, answered 10 business questions in SQL, built a Power BI dashboard, and published the results as an interactive web dashboard. On the live site, you can filter by gender, category, season and subscription, and every chart updates instantly.

LIVE DEMO : https://customertrendanalysis.vercel.app/

Key insights
	Finding
Revenue	$233,081 from 3,900 orders, with an average order of $59.76
Top category	Clothing brings in 44.7% of revenue, and Accessories 31.8%
Gender split	Male customers generate 67.7% of revenue
Subscriptions	Subscribers spend no more than non-subscribers ($59.49 vs $59.87)
Loyalty	80% of customers have made 10+ purchases, but only 28% of repeat buyers subscribe
Discounts	43% of orders use a discount. Hats, sneakers and coats are discounted about half the time

Recommendations: redesign the subscription programme around loyal customers, reduce discount dependence on high-discount items, and invest in acquiring new customers (only 2% of customers are new).

What's inside
File	Description
Customer_Shopping_Behavior_Analysis.ipynb	Cleaning, EDA and feature engineering (age groups, purchase frequency)
customer_behavior_sql_queries.sql	10 business questions using CTEs, window functions and CASE
customer_behavior_dashboard.pbix	Power BI dashboard
index.html	Interactive web dashboard, deployed on Vercel
Customer Shopping Behavior Analysis.pdf	Full report
Run locally
bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install pandas sqlalchemy psycopg2-binary jupyter
jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb

