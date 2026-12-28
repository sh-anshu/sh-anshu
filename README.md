# Hi, I’m Anshu Sharma

I build Power BI dashboards and use SQL and Python to check the numbers behind them.

### [Which customers account for most sales?](https://github.com/sh-anshu/ecommerce-rfm-analysis)

I used PostgreSQL to group 5,878 customers by recency, frequency and spending (RFM). The **Champions** scored highly on all three measures.

[![Champions made up 21.4% of customers and accounted for 67.5% of gross sales in the Online Retail II analysis. See the full case study.](https://raw.githubusercontent.com/sh-anshu/sh-anshu/main/assets/customer-mix.svg)](https://github.com/sh-anshu/ecommerce-rfm-analysis)

**A data quality check changed the result.** Two products on one invoice can share a price and quantity. Including product codes in the duplicate check [restored 288,767 sales lines](https://github.com/sh-anshu/ecommerce-rfm-analysis/blob/main/docs/methods.md#changelog) worth **£4.47M**. I added a [regression test](https://github.com/sh-anshu/ecommerce-rfm-analysis/blob/main/tests/smoke.sql) to catch that mistake.

[Preview the dashboard](https://github.com/sh-anshu/ecommerce-rfm-analysis/blob/main/screenshots/segment-explorer.png) · [Read the SQL](https://github.com/sh-anshu/ecommerce-rfm-analysis/blob/main/sql/04_segmentation.sql) · [Check the figures](https://github.com/sh-anshu/ecommerce-rfm-analysis/blob/main/results/segments.csv) · [Data source](https://github.com/sh-anshu/ecommerce-rfm-analysis#source)

### More projects

| Project | What you can explore | Tools |
| --- | --- | --- |
| [Uber ride analysis](https://github.com/sh-anshu/uber-dashboard) | Compare booking trends, cancellation reasons and ratings in the [dashboard PDF](https://github.com/sh-anshu/uber-dashboard/blob/main/uber.pdf). | Power BI |
| [CyGuard](https://github.com/sh-anshu/cyguard-scanner) | Inspect [phishing warning signs](https://github.com/sh-anshu/cyguard-scanner/blob/main/docs/images/result.png) in messages, links and QR codes. | Python, Streamlit, FastAPI |
| [BreastGuard AI](https://github.com/sh-anshu/BreastGuard-AI) | Try an educational classifier built on 30 features from the Wisconsin breast cancer dataset. | Flask, scikit-learn |

[Connect with me on LinkedIn](https://www.linkedin.com/in/anshu-sharma-78a9b7339/)
