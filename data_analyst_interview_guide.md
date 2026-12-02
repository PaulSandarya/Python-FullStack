# Data Analyst Interview Guide: Behavioural and Technical Rounds

---

# PART A: BEHAVIOURAL ROUND

## 1. How to Answer: The STAR Method

- **S (Situation):** Set the context in 1 to 2 sentences.
- **T (Task):** State your responsibility or goal.
- **A (Action):** Explain what *you* did, step by step. Use "I", not "we".
- **R (Result):** Share the outcome, ideally with numbers (%, time saved, revenue).
- Keep each answer to about 1.5 to 2 minutes.
- Prepare 5 to 6 strong stories that can be reused for many questions.

## 2. Common Behavioural Questions with Sample Answers

### Q1. Tell me about yourself.
**Structure:** Present, Past, Future.
- Present: your current role or studies and your core skills (SQL, Excel, Power BI/Tableau, Python).
- Past: one or two projects or achievements with impact.
- Future: why this role excites you.

**Sample:** "I'm a data analyst with experience in SQL, Python and Power BI. In my last project I built a sales dashboard that cut weekly reporting time by 60%. I enjoy turning messy data into decisions, and your company's focus on data-driven growth is why I'm excited about this role."

### Q2. Why do you want to become a data analyst / join our company?
- Mention your interest in problem solving with data.
- Link to the company's product, domain or data scale.
- Show you researched them (industry, recent news, tools).

### Q3. Describe a project you are proud of.
- Pick a project with a clear business problem.
- Explain data source, cleaning, analysis, tools and final insight.
- End with measurable impact.

### Q4. Tell me about a time you worked with messy or incomplete data.
- **S/T:** Dataset had missing values, duplicates, inconsistent formats.
- **A:** Profiled the data, documented issues, handled nulls (impute vs drop, with reasoning), standardised formats, validated against a trusted source.
- **R:** Improved data accuracy and made the analysis reliable.

### Q5. Tell me about a time you had to explain complex findings to a non-technical audience.
- Show you simplified jargon, used visuals, led with the "so what", and gave recommendations.
- Example result: stakeholders approved a change based on your chart.

### Q6. Tell me about a time you disagreed with a teammate or stakeholder.
- Stay professional and focus on data, not personalities.
- Show you listened, presented evidence, and reached a compromise or test.

### Q7. Tell me about a time you made a mistake in your analysis.
- Be honest and own it.
- Explain how you found it, corrected it, informed stakeholders, and added a check to prevent repeats (peer review, validation queries).

### Q8. How do you handle tight deadlines or multiple requests?
- Clarify priorities with stakeholders.
- Break work into milestones.
- Communicate early about trade-offs.
- Automate repeated tasks.

### Q9. Tell me about a time you used data to influence a decision.
- State the question, the analysis, the insight and the decision made.
- Quantify the outcome (cost saved, conversion up, churn down).

### Q10. Tell me about a time you learned a new tool or skill quickly.
- Example: learned Power BI in two weeks to meet a project need; built a working dashboard and documented it for the team.

### Q11. How do you handle ambiguous requirements?
- Ask clarifying questions: goal, audience, metric definitions, deadline.
- Confirm understanding in writing.
- Deliver a quick prototype and iterate.

### Q12. Where do you see yourself in 3 to 5 years?
- Growing in analytics depth (advanced stats, ML basics), domain expertise, and possibly leading projects.

### Q13. What is your biggest strength and weakness?
- Strength: tie to the role (attention to detail, storytelling with data).
- Weakness: a real one that you are actively improving (for example, over-polishing dashboards, now using time-boxing).

## 3. More Behavioural Questions to Practise

- Tell me about a time you had to meet a very tight deadline.
- Describe a time you received critical feedback. What did you do?
- Tell me about a time your analysis did not support what a stakeholder expected.
- How do you prioritise when everything is urgent?
- Describe a time you went above and beyond.
- Tell me about a time you automated a process.
- Describe a time you worked in a team to achieve a goal.
- How do you keep up with new tools and trends?
- Tell me about a time you had to work with a difficult stakeholder.
- What would you do if you found a data quality issue right before a presentation?

## 4. Tips for the Behavioural Round

- Always include numbers in your results.
- Do not blame others.
- Show curiosity, ownership and communication skills.
- Ask 2 to 3 smart questions at the end (team structure, data stack, how success is measured).

---

# PART B: TECHNICAL ROUND

## 5. SQL

### 5.1 Concepts Frequently Asked

| Question | Short Answer |
|----------|--------------|
| `WHERE` vs `HAVING` | `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation. |
| `INNER JOIN` vs `LEFT JOIN` | Inner returns only matches; left returns all left rows plus matches (NULL where none). |
| `UNION` vs `UNION ALL` | `UNION` removes duplicates; `UNION ALL` keeps them and is faster. |
| `DELETE` vs `TRUNCATE` vs `DROP` | `DELETE` removes rows (can filter, can roll back); `TRUNCATE` removes all rows quickly; `DROP` removes the table itself. |
| Primary key vs Foreign key | Primary key uniquely identifies a row; foreign key references a primary key in another table. |
| `RANK` vs `DENSE_RANK` vs `ROW_NUMBER` | `RANK` leaves gaps after ties; `DENSE_RANK` has no gaps; `ROW_NUMBER` gives unique numbers. |
| CTE vs Subquery | CTE (`WITH`) is named, reusable and more readable; subquery is inline. |
| What is an index? | A structure that speeds up reads at the cost of slower writes and extra storage. |
| Normalisation | Organising data to reduce redundancy (1NF, 2NF, 3NF). |
| `COUNT(*)` vs `COUNT(col)` | `COUNT(*)` counts all rows; `COUNT(col)` skips NULLs. |

### 5.2 Practice Queries

**1. Second highest salary**
```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**2. Nth highest salary using window function**
```sql
SELECT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
) t
WHERE rnk = 3;
```

**3. Find duplicate records**
```sql
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**4. Top 3 products by sales in each category**
```sql
SELECT *
FROM (
    SELECT category, product, SUM(sales) AS total_sales,
           ROW_NUMBER() OVER (PARTITION BY category ORDER BY SUM(sales) DESC) AS rn
    FROM sales
    GROUP BY category, product
) t
WHERE rn <= 3;
```

**5. Running total**
```sql
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;
```

**6. Month-over-month growth**
```sql
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       (revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0
         / LAG(revenue) OVER (ORDER BY month) AS growth_pct
FROM monthly_revenue;
```

**7. Customers who never placed an order**
```sql
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

**8. Employees earning more than their manager**
```sql
SELECT e.name
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

**9. Delete duplicate rows keeping one**
```sql
DELETE FROM users
WHERE id NOT IN (
    SELECT MIN(id) FROM users GROUP BY email
);
```

**10. Retention: users active on consecutive days**
```sql
SELECT DISTINCT a.user_id
FROM logins a
JOIN logins b
  ON a.user_id = b.user_id
 AND b.login_date = a.login_date + INTERVAL '1 day';
```

### 5.3 SQL Tips
- Always clarify table structure and edge cases (NULLs, ties, duplicates).
- Mention query order: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`.
- Talk through your logic before and while writing.

---

## 6. Excel

### Key Topics
- **Lookups:** `VLOOKUP`, `HLOOKUP`, `INDEX` + `MATCH`, `XLOOKUP`.
- **Conditional:** `IF`, `IFS`, `SUMIF(S)`, `COUNTIF(S)`, `AVERAGEIF(S)`.
- **Text:** `LEFT`, `RIGHT`, `MID`, `TRIM`, `CONCAT`, `TEXTJOIN`.
- **Date:** `TODAY`, `DATEDIF`, `EOMONTH`, `NETWORKDAYS`.
- **Analysis:** Pivot tables, slicers, Power Query, data validation, conditional formatting.

### Common Questions
| Question | Answer |
|----------|--------|
| `VLOOKUP` limitations | Looks only to the right, breaks if columns are inserted (with fixed index), slower. `XLOOKUP` or `INDEX/MATCH` is better. |
| Absolute vs relative reference | `$A$1` stays fixed; `A1` changes when copied. |
| What is a pivot table? | A tool to summarise, group and analyse large data quickly. |
| How to remove duplicates? | Data → Remove Duplicates, or use `UNIQUE()`. |
| What is Power Query? | An ETL tool inside Excel for cleaning and transforming data. |

---

## 7. Statistics and Probability

### Core Concepts
- **Mean, median, mode:** use median when data is skewed or has outliers.
- **Variance and standard deviation:** measure spread.
- **Normal distribution:** bell curve; about 68%, 95%, 99.7% of data lie within 1, 2, 3 standard deviations.
- **Correlation vs causation:** correlation does not imply causation.
- **Central Limit Theorem:** sample means approach a normal distribution as sample size grows.

### Hypothesis Testing
- **Null hypothesis (H0):** no effect or difference.
- **Alternative hypothesis (H1):** there is an effect.
- **p-value:** probability of seeing results at least as extreme if H0 is true. If p < 0.05, reject H0.
- **Type I error:** false positive (rejecting a true H0).
- **Type II error:** false negative (failing to reject a false H0).
- **Confidence interval:** range likely to contain the true parameter.

### Common Tests
| Test | Use |
|------|-----|
| t-test | Compare means of two groups |
| Chi-square | Relationship between categorical variables |
| ANOVA | Compare means across 3+ groups |
| Z-test | Large samples with known variance |

### A/B Testing
1. Define the hypothesis and success metric.
2. Calculate required sample size.
3. Randomise users into control and variant.
4. Run for a fixed period (avoid peeking early).
5. Test for significance and practical impact.
6. Decide and document.

### Frequently Asked
- What is an outlier and how do you handle it? (Detect with IQR or z-score; investigate, then keep, cap or remove with justification.)
- How do you handle missing data? (Drop, mean/median/mode imputation, forward fill, model-based; depends on the pattern and amount.)
- What is overfitting? (Model learns noise; performs well on training data but poorly on new data.)
- Explain precision vs recall. (Precision = TP / (TP + FP); Recall = TP / (TP + FN).)

---

## 8. Python for Data Analysis

### Pandas Essentials
```python
import pandas as pd

df = pd.read_csv("data.csv")          # Load data
df.head()                              # First 5 rows
df.info()                              # Column types and nulls
df.describe()                          # Summary statistics
df.isnull().sum()                      # Count missing values
df.dropna()                            # Drop rows with nulls
df["col"].fillna(df["col"].mean())     # Fill nulls with mean
df.drop_duplicates()                   # Remove duplicates
df[df["sales"] > 1000]                 # Filter rows
df.groupby("region")["sales"].sum()    # Group and aggregate
df.sort_values("sales", ascending=False)
pd.merge(df1, df2, on="id", how="left")  # Join
df.pivot_table(values="sales", index="region", columns="month", aggfunc="sum")
df["date"] = pd.to_datetime(df["date"])  # Convert to datetime
```

### Common Questions
| Question | Answer |
|----------|--------|
| `loc` vs `iloc` | `loc` uses labels; `iloc` uses integer positions. |
| `merge` vs `join` vs `concat` | `merge` joins on columns (SQL-like); `join` joins on index; `concat` stacks frames. |
| `apply` vs vectorised operations | Vectorised is much faster; use `apply` only when necessary. |
| List vs tuple | Lists are mutable; tuples are immutable. |
| Series vs DataFrame | Series is 1-D; DataFrame is 2-D table. |

### Practice Problems
1. Find the top 5 customers by total spend.
2. Calculate month-over-month growth for sales.
3. Remove outliers using the IQR method.
4. Create a new column categorising age into groups using `pd.cut`.
5. Find the percentage of missing values per column.

```python
# Outliers using IQR
q1, q3 = df["price"].quantile([0.25, 0.75])
iqr = q3 - q1
clean = df[(df["price"] >= q1 - 1.5 * iqr) & (df["price"] <= q3 + 1.5 * iqr)]
```

### Visualisation
- **Matplotlib / Seaborn:** line, bar, scatter, histogram, box plot, heatmap.
- Choose the chart by purpose: trend (line), comparison (bar), distribution (histogram/box), relationship (scatter), composition (stacked bar; pie sparingly).

---

## 9. BI Tools (Power BI / Tableau)

| Question | Answer |
|----------|--------|
| What is a dashboard vs report? | Report: detailed, multi-page; dashboard: single-page summary of key metrics. |
| What is DAX? | Formula language in Power BI for measures and calculated columns. |
| Calculated column vs measure | Column is computed per row and stored; measure is computed at query time based on filter context. |
| Star schema | One central fact table connected to dimension tables; best for performance. |
| Import vs DirectQuery | Import loads data into memory (fast); DirectQuery queries the source live (fresh but slower). |
| Row-level security | Restricts data visible to users based on roles. |
| Dashboard best practices | Clear title, few KPIs on top, consistent colours, avoid clutter, interactive filters. |

Sample DAX:
```
Total Sales = SUM(Sales[Amount])
YoY Growth = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Date[Date]))
```

---

## 10. Data Cleaning and Analysis Process

**Typical workflow**
1. Understand the business question.
2. Collect and extract data (SQL, APIs, files).
3. Profile data (types, nulls, ranges, duplicates).
4. Clean (handle missing, fix types, standardise, remove duplicates).
5. Explore (EDA: distributions, correlations, trends).
6. Analyse and model (segmentation, cohorts, tests).
7. Visualise and communicate insights.
8. Recommend actions and monitor results.

**Data quality checks**
- Completeness, accuracy, consistency, uniqueness, timeliness.

---

## 11. Business Metrics and Case Questions

### Key Metrics
- **Revenue metrics:** Revenue, AOV (average order value), ARPU, LTV, CAC.
- **Growth:** MAU/DAU, conversion rate, retention, churn rate.
- **Funnel:** Visit → Sign-up → Activation → Purchase.
- **Ops:** Delivery time, defect rate, utilisation.

### Case Question Framework
1. **Clarify** the goal and define the metric.
2. **Break down** the problem (segment by time, region, product, user type).
3. **Hypothesise** causes.
4. **Check data** to validate each hypothesis.
5. **Recommend** actions and define how you will measure success.

### Sample Cases
- **Sales dropped 15% last month. How would you investigate?**
  Check data issues first; then split by region, product, channel, customer segment; compare with seasonality; look at pricing, competitors and marketing changes.
- **How would you measure the success of a new feature?**
  Define the goal; pick metrics (adoption, engagement, retention, conversion); run an A/B test; compare against a baseline.
- **How would you identify churned customers?**
  Define churn (for example, no activity for 30 days); build features (frequency, recency, tickets); analyse patterns; segment and recommend retention actions.
- **Which metric would you track for an e-commerce site?**
  Conversion rate, AOV, cart abandonment, repeat purchase rate, CAC, LTV.

---

## 12. Quick Revision Checklist

**SQL**
- [ ] Joins, GROUP BY, HAVING
- [ ] Window functions (RANK, LAG, LEAD, running totals)
- [ ] CTEs and subqueries
- [ ] Duplicates, NULL handling, date functions

**Excel**
- [ ] XLOOKUP / INDEX-MATCH
- [ ] Pivot tables
- [ ] SUMIFS / COUNTIFS

**Statistics**
- [ ] Hypothesis testing, p-value
- [ ] A/B testing
- [ ] Distributions, outliers

**Python**
- [ ] Pandas cleaning and aggregation
- [ ] Merging data
- [ ] Basic plots

**BI**
- [ ] Dashboard design
- [ ] DAX basics
- [ ] Star schema

**Soft skills**
- [ ] 5 to 6 STAR stories ready
- [ ] Questions to ask the interviewer
- [ ] Company and domain research done

---

## 13. Questions to Ask the Interviewer

- What does the data stack look like (warehouse, BI tools)?
- How do analysts work with business stakeholders day to day?
- What are the biggest data challenges the team is facing?
- How is success measured for this role in the first 6 months?
- What learning and growth opportunities does the team offer?

---

## 14. Final Tips

- Think aloud during technical questions; interviewers value your reasoning.
- If stuck, clarify assumptions and start with a simple solution, then improve.
- Practise on platforms such as LeetCode (SQL), HackerRank, StrataScratch and DataLemur.
- Build 2 to 3 portfolio projects (dashboard, SQL analysis, Python EDA) and be ready to explain each end to end.
- Stay calm, be honest about what you do not know, and show willingness to learn.

**Good luck with your interviews!**
