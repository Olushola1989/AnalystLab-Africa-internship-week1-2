# AnalystLab-Africa-internship-week1-2
Data Analytics Internship — Summary Report
AnalystLab Africa · Batch B · June–August 2026
Olushola
June 14, 2026


Dataset 1: Netflix Titles
8,807 rows · 12 columns · Movies & TV Shows
Source: Kaggle
Dataset 2: Online Retail
541,909 rows · 8 columns · UK e-commerce transactions
Source: UCI Machine Learning Repository


1. DATA CLEANING CHALLENGES
Netflix Titles
~30% of 'director' and 'cast' columns were missing — filled with 'Unknown'
'date_added' stored as text; converted to datetime and standardized to YYYY-MM-DD
'duration' embedded units (e.g. '90 min'); split into numeric column + unit column
'listed_in' (genre) contained multi-value strings requiring text standardization
Column names renamed to snake_case for MySQL compatibility (e.g. 'Show ID' → 'show_id')
Online Retail
~25% of 'CustomerID' values were null; rows retained but flagged for analysis
'InvoiceDate' stored as text; required STR_TO_DATE conversion in MySQL Workbench
Negative quantities and zero unit prices identified as cancellations/errors — removed
~5,268 duplicate rows removed using pandas drop_duplicates()
Outliers in Quantity and UnitPrice capped using IQR method to reduce skew


2. KEY EDA FINDINGS
Netflix Titles
Movies make up ~69% of content vs. 31% TV Shows
Content additions peaked in 2019–2020, with a sharp rise from 2016 onward
The United States, India, and the UK are the top three content-producing countries
'Dramas', 'Comedies', and 'Documentaries' are the top three genres on the platform
The majority of content is rated TV-MA (mature audiences), followed by TV-14
Online Retail
The United Kingdom accounts for the vast majority (~91%) of total transactions
November 2011 recorded the highest sales revenue — likely driven by holiday demand
A small group of top 10 products account for a disproportionate share of total quantity sold
Most transactions occur on Thursdays; Sunday records the lowest order volume
Revenue follows a strong seasonal trend — Q4 (Oct–Dec) is consistently the peak period


3. TOP INSIGHTS & BUSINESS RECOMMENDATIONS
Netflix Titles
Netflix's rapid content growth from 2016–2020 reflects an aggressive original content strategy to compete with rivals
The dominance of mature-rated content suggests Netflix's primary target demographic is adults aged 18+
Underrepresentation of African and Middle Eastern content signals an opportunity for regional expansion and diversification
Online Retail
Q4 revenue spikes indicate the business should pre-stock inventory and ramp marketing campaigns from September
Heavy UK market concentration is a business risk; expanding to Germany, France, and EIRE — already in the data — is a viable growth path
High guest/null customer rates (~25%) suggest implementing a loyalty or account-creation incentive to improve customer retention tracking


Python & Pandas
MySQL Workbench
Power BI
Jupyter Notebook


