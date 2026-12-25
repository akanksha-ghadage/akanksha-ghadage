<div align="center">

<img src="banner.png" alt="I check the numbers before I chart them. SQL, Python, Power BI, Excel, dbt, AI and RAG" width="100%"/>

### Hi, I'm Akanksha 👋

**MCA student in Pune (expected June 2027) seeking Data Analyst, Business Analyst or Risk Analyst internships and entry-level roles. Can start immediately, remote or anywhere in India.**<br/>
I use SQL, Python, Power BI, Excel and dbt to reconcile data, test assumptions and turn findings into recommendations. My portfolio includes nine projects and five live Streamlit apps, with a focus on banking, credit risk, product and operations analytics.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akanksha-ghadage-/)
![Location](https://img.shields.io/badge/Based_in-Pune,_India-7B2FBE?style=for-the-badge)
![Status](https://img.shields.io/badge/Open_to-Internships_and_entry--level_roles-2EA44F?style=for-the-badge)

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

Explore the source code, live apps and decision memos below.

<table>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/AI-projects/tree/main/credit-pulse-india"><img src="assets/credit-pulse.png" alt="Credit Pulse India app showing bank credit of Rs 231.8 lakh crore, up 19.5% year on year"/></a></td>
<td valign="top">

### 🏛️ [Credit Pulse India](https://github.com/akanksha-ghadage/AI-projects/tree/main/credit-pulse-india)
**Question.** Where is Indian bank credit growing, how have bad loans moved, and can an AI analyst answer questions about it without making things up?

**Answer.** Bank credit grew **19.5%** in the year to October 2026 (11.3% a year earlier), led by NBFC lending (**+33%**) and gold loans (**+73%**). Farm loans have the highest bad-loan ratio at **5.1%**. Requiring valid sector codes improved Gemini’s read-only SQL from **28/30 to 30/30** on the same known-answer test set.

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
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/AI-projects/tree/main/ops-control-tower"><img src="assets/ops-tower.png" alt="Power BI control tower page showing 54,909 orders shipped, 42.7% on time and 31,438 late"/></a></td>
<td valign="top">

### 📦 [Operations Control Tower](https://github.com/akanksha-ghadage/AI-projects/tree/main/ops-control-tower)
**Question.** Are orders shipped on the day they were promised, and if not, what should change?

**Answer.** **57%** of 54,909 shipped orders were late, because the delivery promise was too short in all four shipping modes. New promise times and a noon cut-off for Same Day would cut that to about **16%** if shipping times stayed the same. The public dataset looks generated by rules, so this shows the method, not a real company.

**Also.** 9 data checks that stop the build, a daily overdue-order check on GitHub Actions, an Excel MIS report and a 3-page Power BI report.

`SQL` `DuckDB` `Python` `Power BI (DAX)` `Excel` `GitHub Actions`

[Root cause note](https://github.com/akanksha-ghadage/AI-projects/blob/main/ops-control-tower/docs/root_cause_note.md) · [Code](https://github.com/akanksha-ghadage/AI-projects/tree/main/ops-control-tower)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/grocery-customer-campaigns"><img src="assets/grocery.png" alt="Grocery app home page showing 503 slipping households, 22% of households and $164,120 of spend lost"/></a></td>
<td valign="top">

### 🛒 [Grocery Customers and Campaigns](https://github.com/akanksha-ghadage/grocery-customer-campaigns)
**Question.** Which customers are cutting their spending, and which coupon campaigns are worth repeating?

**Answer.** **503 of 2,280** households (**22%**) cut their spending by more than half between the first and last quarters, a loss of **$164,120**. The first 100 on the contact list account for 55% of it. Households sent a campaign were already spending more before it began, so I recommended a random holdout test. The source doesn't say whether the data is real or simulated.

**Also.** 1.69 million rows modelled in PostgreSQL and dbt with 48 data tests, and an AI analyst that scored **24/40** on its first test and **39/40** after I made every field in its request compulsory.

`SQL` `PostgreSQL` `dbt` `DuckDB` `Python` `Streamlit` `Gemini` `GitHub Actions`

**[▶ Live app](https://grocery-customer-campaigns.streamlit.app/)** · [Recommendation](https://github.com/akanksha-ghadage/grocery-customer-campaigns/blob/main/reports/recommendation.md) · [Code](https://github.com/akanksha-ghadage/grocery-customer-campaigns)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/mandi-price-tracker"><img src="assets/mandi.png" alt="Mandi Price Tracker app"/></a></td>
<td valign="top">

### 🌾 [Mandi Price Tracker](https://github.com/akanksha-ghadage/mandi-price-tracker)
**Question:** Which mandi is paying the most for my crop today, and has the price suddenly jumped or crashed?

**What I built:** A daily pipeline that loads about **16,000–17,000** Agmarknet price reports into MotherDuck, tests and models the data with dbt, and shows the best-paying mandis in Streamlit. A Mac in India runs ingestion and Telegram alerts. GitHub Actions runs tests and checks freshness. The pipeline removed **827 duplicate rows** from one daily feed.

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

**Answer:** **£9.77M** net sales from 541,909 invoice lines. Excel and SQL match **to the penny in all 13 months**. I traced a **£3,315 credit** to a possible stock-code error and documented the evidence in a finance handoff memo.

`Excel` `Power Query` `XLOOKUP` `SQL`

[Excel dashboard](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation/raw/main/excel/Retail_Sales_Reconciliation.xlsx) · [Finance handoff](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation/blob/main/reports/finance_handoff.md) · [Code](https://github.com/akanksha-ghadage/online-retail-sales-reconciliation)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/AI-projects/tree/main/ab-test-cookie-cats"><img src="assets/abtest.png" alt="A/B test effect by player group"/></a></td>
<td valign="top">

### 🧪 [A/B Test Case Study + Sample-Size Calculator](https://github.com/akanksha-ghadage/AI-projects/tree/main/ab-test-cookie-cats)
**Question:** Should a mobile game move its first gate from level 30 to level 40?

**Answer:** I recommended keeping the gate at level 30. Observed 7-day retention was **0.82 percentage points lower** in the test group (p = 0.002). A sample ratio mismatch was concentrated among players who completed fewer than 30 rounds. Using 30 rounds as a proxy for exposure, the estimated difference was **−0.87 percentage points** (p = 0.11). I built a calculator for sample size and minimum detectable effect.

`Python` `pandas` `SciPy` `statsmodels` `Streamlit` `90,189 players`

**[▶ Live calculator](https://ab-test-sample-size-calculator.streamlit.app/)** · [Decision memo](https://github.com/akanksha-ghadage/AI-projects/blob/main/ab-test-cookie-cats/reports/02_decision_memo.md) · [Code](https://github.com/akanksha-ghadage/AI-projects/tree/main/ab-test-cookie-cats)

</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations"><img src="assets/uber.png" alt="JFK pickup delay heatmap"/></a></td>
<td valign="top">

### 🚕 [Uber Pickup Delay Hotspots](https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations)
**Question:** Where and when do riders wait too long, often enough to fix?

**Answer:** JFK Airport on weekday nights (9 to 10 p.m.): **37.3%** of pickups waited over 10 minutes, against **8.3%** elsewhere in Queens. It ranked first of 149 recurring hotspots across five comparable weeks.

`SQL` `DuckDB` `pandas` `Power BI` `15.36M trips`

[One-page recommendation (PDF)](https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations/blob/main/docs/operations_recommendation.pdf) · [Code](https://github.com/akanksha-ghadage/nyc-uber-pickup-wait-operations)

</td>
</tr>
</table>

---

## Virtual internships

- **Google AI-ML Virtual Intern** (in progress), EduSkills Foundation with Google for Developers, December 2026 to present.
- **AI in Process Intelligence Intern**, EduSkills Foundation with Celonis, October to December 2026. [Verify](https://erpapi.eduskillsfoundation.org/internship-evaluation/verify/1275689/1606273)
- **Business Analyst Intern**, EduSkills Foundation with Celonis, June to August 2026. [Verify](https://certificate.eduskillsfoundation.org/verify/43ce9f8662f00ee93736/43ce9f8662f00ee93736)

## Credentials and research

- **IBM Data Analyst Professional Certificate**, July 2025. [Certificate](https://coursera.org/verify/professional-cert/1KBFV6NOH2GC)
- **Celonis badges**: [Process Intelligence Rising Star, Business](https://www.credly.com/badges/e990554d-9ea7-485e-92c3-ec1c461edcd8/public_url), [Write PQL Queries](https://www.credly.com/badges/41e7032a-f5bf-4bd1-b44a-759d2dd353a2/public_url), [Get Data into Celonis](https://www.credly.com/badges/73ba3b34-2553-46e0-b81d-26ded6959dc2/public_url), [Deliver Business Value with Celonis](https://www.credly.com/badges/9274043e-7500-4a98-9f83-3a1a48292084/public_url) and [Celonis Foundations](https://www.credly.com/badges/7eccec04-94d7-4553-b995-f19404234f4f/public_url), July to November 2026.
- **The Complete dbt Bootcamp: Zero to Hero + Certification Prep**, Udemy, December 2026. [Certificate](https://ude.my/UC-20832c76-5416-4564-95ae-b6fdae354581)
- **HackerRank SQL**, [Advanced](https://www.hackerrank.com/certificates/0e593091a64c), [Intermediate](https://www.hackerrank.com/certificates/738355e46981) and [Basic](https://www.hackerrank.com/certificates/87b20c7864c4), December 2026.
- Co-author of [AI-Powered Mock Test System for Government Exam Preparation](https://www.ijsrd.com/articles/IJSRDV14I80071.pdf), IJSRD, November 2026.

## ✅ How I work

- **Check before I conclude.** Row counts, duplicates and totals are reconciled before any chart is made, and I write down what I excluded and why.
- **Lead with the answer.** My decision memos explain the question, the result and what I would do next.
- **Make it reproducible.** SQL, Python and tests are in the repo, so anyone can rerun the analysis and get the same result.

📚 Python practice notebooks from my coursework: [python_assignments](https://github.com/akanksha-ghadage/python_assignments)

---

<div align="center">

**Hiring for a data, business or risk analyst role or internship? I'd love to talk.**<br/>
[Connect with me on LinkedIn](https://www.linkedin.com/in/akanksha-ghadage-/)

</div>
