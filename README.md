Customer Segmentation & Retention Analysis

An end-to-end analytics project that takes raw e-commerce transaction data and turns it into a customer segmentation model and an interactive Power BI dashboard, with the goal of showing which customers a business should retain, grow, or win back.

I built this to practice moving through a full analytics workflow the way a business would actually use it: clean messy transaction data in Python, quantify customer behaviour with RFM analysis, group customers with K-Means clustering, and then hand the results to a business audience through a Power BI dashboard with clear KPIs and recommended actions.

Project Overview

Most retail businesses don't lack data — they lack a simple way to answer "which customers matter most, and which ones are we about to lose?" This project answers that question using transaction-level e-commerce data for 4,338 customers, segmenting them into four behavioural groups and quantifying exactly how much revenue is tied up in each one.

Workflow: Raw transaction data → Data cleaning (Python/Pandas) → RFM analysis → K-Means clustering → Segment profiling → Power BI dashboard → Retention recommendations

Business Problem

Not all customers are equal, but without segmentation they tend to get treated that way — the same emails, same offers, same follow-up (or lack of it). That means high-value customers don't get the attention that keeps them loyal, and customers who are drifting away don't get flagged until it's too late.

This project addresses that by answering three questions:

Who are our most valuable customers, and are we at risk of losing them?
How much revenue is sitting with customers who haven't purchased in a long time?
What should the business actually do differently for each customer group?
Objectives
Clean and structure raw transaction-level data into customer-level metrics
Apply RFM (Recency, Frequency, Monetary) analysis to quantify purchasing behaviour
Use K-Means clustering to group customers into meaningful, data-driven segments
Quantify revenue at risk and identify high-value customers who are disengaging
Build a Power BI dashboard that communicates the segmentation to a non-technical, business audience
Translate each segment into a concrete retention action
Dataset

The source data is transaction-level e-commerce data (online_retail.xlsx), with one row per item purchased on an invoice — invoice number, customer ID, product description, quantity, unit price, invoice date, and country. Values in the dashboard are shown in £, consistent with a UK-based online retailer.

After cleaning, the analysis covers 4,338 unique customers, representing £8,887,208.89 in total historical revenue.

Data preparation steps actually applied in the notebook:

Removed rows with a missing CustomerID (transactions can't be attributed to a customer without one)
Filled missing Description values with "Unknown"
Removed duplicate rows
Removed cancelled orders (invoice numbers starting with "C")
Removed rows with zero or negative Quantity
Removed rows with zero or negative UnitPrice
Converted CustomerID to integer and InvoiceDate to datetime
Created a TotalAmount column (Quantity × UnitPrice) to calculate spend per line item
Tools & Technologies
Tool	Role in the project
Python (Pandas, NumPy)	Cleaned raw transaction data and aggregated it into customer-level RFM metrics
Matplotlib	Plotted the elbow curve to choose the number of clusters
Scikit-learn (KMeans, StandardScaler)	Scaled the RFM features and clustered customers into segments
Power BI	Built the interactive dashboard used to present segments, KPIs, and recommendations
Google Colab	Development environment for the Python analysis
Analytical Approach
1. Data Preparation

Raw transaction data was loaded and cleaned in Pandas — removing cancellations, invalid quantities/prices, missing customer IDs, and duplicates — then reduced from thousands of individual transaction lines into a clean, customer-level dataset ready for analysis.

2. RFM Analysis

For each customer, three metrics were calculated relative to an analysis date set one day after the most recent transaction in the dataset:

Recency — days since the customer's last purchase (lower = better; a recently active customer)
Frequency — number of distinct invoices/orders placed (higher = more engaged)
Monetary — total amount spent (higher = more valuable)

These three numbers tell a simple story on their own: a customer who bought recently, buys often, and spends a lot is a very different customer from one who bought once, a long time ago, for very little. Each customer was also scored 1–5 on each metric using quintile-based scoring (pd.qcut), which is a standard way to rank customers relative to the rest of the customer base rather than against an arbitrary fixed number.

3. Customer Segmentation

The Recency, Frequency, and Monetary values were standardised (StandardScaler) so that no single metric — like Monetary, which naturally has a much wider range than Recency — dominated the clustering purely because of its scale.

4. K-Means Clustering

K-Means was used to group customers with similar RFM behaviour, rather than to predict any outcome. The number of clusters was chosen using the elbow method, testing K from 1 to 10 and plotting inertia to find the point where adding more clusters stopped meaningfully improving the fit. K = 4 was selected, and each customer was assigned to a cluster based on their scaled RFM values.

The four resulting clusters were reviewed against their average Recency, Frequency, and Monetary values and manually labelled based on their behaviour:

Segment	Customers	Avg. Recency (days)	Avg. Frequency (orders)	Avg. Monetary (£)	Total Revenue (£)
Champions	13	7.4	82.5	127,187.96	1,653,443.47
Loyal Customers	204	15.5	22.3	12,690.50	2,588,862.08
Regular Customers	3,054	43.7	3.7	1,353.63	4,133,971.70
At Risk Customers	1,067	248.1	1.6	478.85	510,931.64

Champions buy often, buy recently, and spend far more per customer than any other group — 13 customers alone account for roughly £1.65M in revenue. Loyal Customers are the next tier down but still highly engaged. Regular Customers are the largest group by headcount and contribute the most total revenue, but individually they buy less often. At Risk Customers haven't purchased in an average of 248 days and represent customers who were active once but have gone quiet.

5. Customer Risk Analysis

Beyond the four core segments, the dashboard calculates a High Value Customers at Risk measure — At Risk customers whose historical spend is still meaningful (above £200) rather than one-off, low-value buyers. This flags 736 customers worth actively winning back rather than writing off, out of the 1,067 total At Risk customers.

6. Power BI Dashboard

The final RFM and cluster dataset was exported to CSV and loaded into Power BI to build a three-page dashboard aimed at a business audience rather than a technical one — see below.

Dashboard

The dashboard is built as three focused pages, moving from a high-level summary down to individual customer-level action.

Page 1 — Executive Summary

Four KPI cards give an at-a-glance view of the customer base: Total Revenue, Total Customers, Average Customer Value, and Average Purchase Frequency. Below them, a Revenue by Customer Segment bar chart and a Customers by Segment column chart show how revenue and headcount are distributed across the four groups — making it immediately clear that a small number of Champions and Loyal customers punch well above their weight in revenue terms.

![Executive Summary](images/dashboard-executive-summary.png)

Page 2 — Customer Behavior & Segment Profile

This page goes one level deeper into why each segment looks the way it does:

Average Customer Spend by Segment — bar chart comparing spend across segments
Recency vs Frequency by Customer Segment — a scatter chart plotting how recently vs. how often each segment purchases, which visually separates Champions (recent, frequent) from At Risk customers (distant, infrequent)
Average RFM Scores by Customer Segment — column chart comparing average R, F, and M scores side by side per segment
Average Purchase Frequency by Segment — column chart isolating purchase frequency across groups

![Customer Behavior](images/dashboard-customer-behavior.png)

Page 3 — Operational Action & Customer Retention

The most business-facing page. Four KPI cards surface the numbers that matter for retention decisions: Revenue at Risk (£510.9K), At Risk Customers (1,067), High Value Customers at Risk (736), and Champion Customers (13).

Below that sits a customer-level table — Customer ID, Customer Segment, Recency (Days), Purchase Frequency, and Total Spend (£) — with conditional colour formatting on Recency, so customers are flagged green, yellow, orange, or red depending on how long it's been since their last purchase (using 30/90/180-day thresholds). It turns a plain table into something a retention team could actually work from without needing to filter or sort anything themselves.

Alongside the table is a Strategic Marketing Playbook panel, mapping each segment to specific recommended actions (see Customer Retention Strategy below).

![Action Plan](images/dashboard-action-plan.png)

Note: the dashboard uses Power BI's built-in cross-highlighting — clicking a segment in any chart filters the related visuals on the same page — rather than a separate slicer panel.

Key Insights
A tiny group drives disproportionate value. Champions make up just 0.3% of customers (13 people) but generated £1.65M in revenue — an average of over £127K per customer.
Regular Customers are the backbone of total revenue. At 3,054 customers, they're the largest segment and contribute the most total revenue (£4.13M) even though their average spend per customer is modest.
£510,931.64 in historical revenue sits with customers who have gone quiet. At Risk Customers haven't purchased in an average of 248 days.
736 of the 1,067 At Risk customers are still worth pursuing. They aren't one-off, low-value buyers — their past spend (above £200) suggests they're worth a win-back attempt rather than being written off.
Loyal Customers are a solid second tier. 204 customers, purchasing on average every ~2 weeks, contributing £2.59M — a group with clear potential to be moved toward Champion-level engagement.
Customer Retention Strategy

Each segment is paired with a specific action in the dashboard's Strategic Marketing Playbook, rather than a generic "engage more" recommendation:

Segment	Behaviour	Recommended Action
Champions	Buy recently, frequently, and spend the most	Reward with VIP loyalty benefits; provide early access to new products; maintain engagement without excessive discounting
Loyal Customers	Consistent, frequent buyers just below Champion level	Promote premium products; cross-sell complementary items; encourage referrals
Regular Customers	Largest group, moderate recency and frequency	Send personalised product recommendations; offer bundle discounts; increase purchase frequency
At Risk Customers	Long time since last purchase, low frequency	Launch win-back email campaigns; offer limited-time discounts; prioritise high-value customers for follow-up

The logic behind this table is the core of the project: a segment on its own is just a label, but pairing it with why the customer behaves that way and what to do about it is what makes the analysis useful to a business rather than just descriptive.

Key Skills Demonstrated
Data cleaning & preparation — turning messy, transaction-level data (missing IDs, cancellations, invalid values, duplicates) into an analysis-ready dataset using Pandas
RFM analysis — quantifying customer behaviour into Recency, Frequency, and Monetary metrics and quintile-based scores
Feature scaling & unsupervised machine learning — using StandardScaler and K-Means to group customers by behaviour, with cluster count chosen via the elbow method
Segment interpretation — translating cluster output into business-readable labels (Champions, Loyal, Regular, At Risk) grounded in each group's actual averages
Business Intelligence & dashboard design — building a multi-page Power BI report with KPI cards, comparative charts, a conditionally-formatted customer table, and a business-facing recommendations panel
Business communication — connecting technical output (clusters, scores) to plain-language, segment-specific recommendations a retention or marketing team could act on directly
