<div align="center">

<img src="banner.png" alt="Akanksha Ghadage, Data Analyst" width="100%"/>

### Hi, I'm Akanksha 👋

**MCA student in Pune (graduating 2027) looking for a Data Analyst / Business Intelligence internship.**<br/>
I clean and check data before I trust it, find the one number that matters, and turn it into a clear recommendation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akanksha-ghadage-/)
![Location](https://img.shields.io/badge/Based_in-Pune,_India-7B2FBE?style=for-the-badge)
![Status](https://img.shields.io/badge/Open_to-Internships-2EA44F?style=for-the-badge)

[![HackerRank SQL (Advanced) certified](https://img.shields.io/badge/HackerRank-SQL_(Advanced)_certified-00EA64?style=for-the-badge&logo=hackerrank&logoColor=white)](https://www.hackerrank.com/certificates/0e593091a64c)

</div>

---

## 🧰 Tools I use

| Area | Tools |
|---|---|
| **Query and analyse** | [![SQL](https://img.shields.io/badge/SQL-HackerRank_certified-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.hackerrank.com/certificates/0e593091a64c) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFC107?style=flat-square&logo=duckdb&logoColor=black) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat-square&logo=delta&logoColor=white) |
| **Report and visualise** | ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Excel](https://img.shields.io/badge/Excel_·_Power_Query-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) |
| **Statistics** | ![A/B testing](https://img.shields.io/badge/A%2FB_testing-6E40C9?style=flat-square) ![Hypothesis tests](https://img.shields.io/badge/Hypothesis_tests_·_CIs-6E40C9?style=flat-square) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) |
| **Data pipelines** | ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **AI, checked** | ![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Text-to-SQL](https://img.shields.io/badge/Text--to--SQL_·_accuracy_tests-6E40C9?style=flat-square) ![RAG](https://img.shields.io/badge/RAG_with_citations-6E40C9?style=flat-square) |

---

## 📊 Projects

Every project starts with a business question and ends with an answer and a recommendation. Click a title to see the code, the dashboard and a one-page summary.

<table>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/AI-projects/tree/main/credit-pulse-india"><img src="assets/credit-pulse.png" alt="Credit Pulse India app showing bank credit of Rs 231.8 lakh crore, up 19.5% year on year"/></a></td>
<td valign="top">

### 🏛️ [Credit Pulse India](https://github.com/akanksha-ghadage/AI-projects/tree/main/credit-pulse-india)
**Question.** Where is Indian bank credit growing, how have bad loans moved, and can an AI analyst answer questions about it without making things up?

**Answer.** Bank credit grew **19.5%** in the year to October 2026 (11.3% a year earlier), led by NBFC lending (**+33%**) and gold loans (**+73%**). Farm loans have the highest bad-loan ratio at **5.1%**. The AI analyst writes SQL you can check and scored **30/30** on a known-answer test after a prompt fix.

**Also.** A PySpark + Delta lakehouse (bronze, silver, gold) tested against the main build, a Power BI model with 19 DAX measures, a daily rupee anomaly alert and a weekly AI brief where code drops any sentence with an unchecked number.

`SQL` `Python` `PySpark` `Delta Lake` `Power BI (DAX)` `DuckDB` `Gemini` `GitHub Actions` `RBI data`

**[▶ Live app](https://credit-pulse-india.streamlit.app/)** · [Decision memo](https://github.com/akanksha-ghadage/AI-projects/blob/main/credit-pulse-india/docs/memo.md) · [Code](https://github.com/akanksha-ghadage/AI-projects/tree/main/credit-pulse-india)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/AI-projects/tree/main/loan-default-ai-sql-audit"><img src="assets/credit-risk-lab.png" alt="Credit Risk Lab preview showing next-month default rates and AI SQL audit scores"/></a></td>
<td valign="top">

### 💳 [Credit Risk Lab](https://github.com/akanksha-ghadage/AI-projects/tree/main/loan-default-ai-sql-audit)
**Question.** Which repayment patterns preceded default, and could AI answer credit-risk questions correctly in SQL?

**Answer.** On 30,000 Taiwanese credit-card accounts, next-month default was **60.0%** with three or more delayed months and **11.7%** with none. One model scored **8/30** with raw tables and **20/30** with documented dbt views.

`DuckDB` `dbt` `Python` `Streamlit`

**[▶ Live app](https://credit-risk-lab-akanksha.streamlit.app/)** · [Decision memo](https://github.com/akanksha-ghadage/AI-projects/blob/main/loan-default-ai-sql-audit/reports/decision_memo.pdf) · [Code](https://github.com/akanksha-ghadage/AI-projects/tree/main/loan-default-ai-sql-audit)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/mandi-price-tracker"><img src="assets/mandi.png" alt="Mandi Price Tracker app"/></a></td>
<td valign="top">

### 🌾 [Mandi Price Tracker](https://github.com/akanksha-ghadage/mandi-price-tracker)
**Question:** Which mandi is paying the most for my crop today, and has the price suddenly jumped or crashed?

**What I built:** A daily pipeline on government data (data.gov.in, about 16,000 prices a day across India). It cleans and models the data with dbt, runs data-quality tests, shows the best-paying mandis in a public app and sends Telegram alerts when a price moves 25% from its normal level. Along the way it found and removed 827 duplicate rows in a single day's government feed.

`Python` `SQL` `dbt` `DuckDB` `Streamlit` `GitHub Actions`

**[▶ Live app](https://mandi-price-tracker-akanksha-ghadage.streamlit.app/)** · [Code](https://github.com/akanksha-ghadage/mandi-price-tracker)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/bank-campaign-conversion"><img src="assets/bank.png" alt="Conversion by number of contacts chart"/></a></td>
<td valign="top">

### 🏦 [Bank Campaign Conversion](https://github.com/akanksha-ghadage/bank-campaign-conversion)
**Question:** Where should a bank spend its limited calling time?

**Answer:** Conversion falls from **14.6%** after one call to **5.8%** after six or more. One segment used **23,268 calls for just 150 sign-ups**. I recommended a randomised test of stopping after five attempts.

`Python` `SQL` `Power BI` `45,211 records`

[Decision memo (PDF)](https://github.com/akanksha-ghadage/bank-campaign-conversion/blob/main/campaign_recommendation.pdf) · [Code](https://github.com/akanksha-ghadage/bank-campaign-conversion)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/online-retail-sales-reconciliation"><img src="assets/retail.png" alt="Excel reconciliation dashboard"/></a></td>
<td valign="top">

### 🧾 [Retail Sales Reconciliation](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation)
**Question:** What are the real net sales once returns and credits are taken out, and does every number tie back to source?

**Answer:** **£9.77M** net sales from 541,909 invoice lines. Excel and SQL match **to the penny in all 13 months**. I flagged a £3,315 credit booked to the wrong product for finance to review.

`Excel` `Power Query` `XLOOKUP` `SQL`

[Excel dashboard](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation/raw/main/excel/Retail_Sales_Reconciliation.xlsx) · [Finance handoff](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation/blob/main/reports/finance_handoff.md) · [Code](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/AI-projects/tree/main/ab-test-cookie-cats"><img src="assets/abtest.png" alt="A/B test effect by player group"/></a></td>
<td valign="top">

### 🧪 [A/B Test Case Study + Sample-Size Calculator](https://github.com/akanksha-ghadage/AI-projects/tree/main/ab-test-cookie-cats)
**Question:** Should a mobile game move its first gate from level 30 to level 40?

**Answer:** No. 7-day retention dropped **0.82 pp** (p = 0.002). I also found the test's 50/50 split was broken, traced it to players who quit early, and corrected the estimate. Built a free calculator so anyone can plan a test.

`Python` `pandas` `SciPy` `statsmodels` `Streamlit` `90,189 players`

**[▶ Live calculator](https://ab-test-sample-size-calculator.streamlit.app/)** · [Decision memo](https://github.com/akanksha-ghadage/AI-projects/blob/main/ab-test-cookie-cats/reports/02_decision_memo.md) · [Code](https://github.com/akanksha-ghadage/AI-projects/tree/main/ab-test-cookie-cats)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations"><img src="assets/uber.png" alt="JFK pickup delay heatmap"/></a></td>
<td valign="top">

### 🚕 [Uber Pickup Delay Hotspots](https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations)
**Question:** Where and when do riders wait too long, often enough to fix?

**Answer:** JFK Airport on weekday nights (9 to 10 p.m.): **37.3%** of pickups waited over 10 minutes, against **8.3%** elsewhere in Queens. It ranked first of 149 recurring hotspots, every week of the month.

`SQL` `DuckDB` `pandas` `Power BI` `15.36M trips`

[One-page recommendation (PDF)](https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations/blob/main/docs/operations_recommendation.pdf) · [Code](https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations)

</td>
</tr>
</table>

---

## ✅ How I work

- **Check before I conclude.** Row counts, duplicates and totals are reconciled before any chart is made, and I write down what I excluded and why.
- **Lead with the answer.** Each project has a one-page memo: the question, the number, and what I would do next.
- **Make it reproducible.** SQL, Python and tests are in the repo, so anyone can rerun the analysis and get the same result.

📚 Python practice notebooks from my coursework: [python_assignments](https://github.com/akanksha-ghadage/python_assignments)

---

<div align="center">

**Hiring for a data or BI internship? I'd love to talk.**<br/>
[Connect with me on LinkedIn](https://www.linkedin.com/in/akanksha-ghadage-/)

</div>
