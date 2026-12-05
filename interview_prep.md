# Interview Preparation: Marion Oduor

Prepared answers for a Junior Data Analyst interview. The questions, follow-ups and order match my mock interview reflection (`mock_interview_reflection.md`). Each main answer is about 130 words or fewer, which is 60 to 90 seconds spoken. Every answer ties to a project in my repositories.

| Question | Topic                                                               | Type                     |
| -------- | ------------------------------------------------------------------- | ------------------------ |
| 1        | Tell me about yourself                                              | Opening                  |
| 2 to 6   | LEFT JOIN, missing data, mean vs median, p-value, sudden sales drop | Five technical questions |
| 7        | Activation rate by channel in SQL                                   | Live SQL exercise        |
| 8 and 9  | Messy data, critical feedback                                       | Two STAR stories         |
| 10       | My questions for the interviewer                                    | Closing                  |

---

## Question 1: Tell me about yourself

I'm a junior data analyst trained through the PLP Data Analytics programme. I've completed six projects, from cleaning and SQL to statistical testing, dashboards and executive reporting. My strongest piece is my capstone, where I analysed a fintech app's acquisition channels and found that Referral users were far more likely to stay active: 51% were still transacting in month 3, against 34% for Social. I like work that is reproducible and ends in a clear recommendation. I'm looking for a junior analyst role where I can turn data into decisions a team can act on.

---

## Part 1: Five technical questions

### Question 2: What is a LEFT JOIN, and when would you use it?

A LEFT JOIN keeps every row from the left table and attaches the matching rows from the right table. Where there is no match, the right-hand columns are NULL. An INNER JOIN would drop those rows. I use a LEFT JOIN when the left table is the population I'm measuring. In my capstone, the activation rate needed all users in the denominator, including people who never made a payment, so I joined `users` to `transactions`. I count with `COUNT(DISTINCT ...)`, because a one-to-many join repeats the left rows.

**Follow-up: What goes wrong if you filter the right table in WHERE?**
It turns the LEFT JOIN into an INNER JOIN, because unmatched rows have NULL and the WHERE condition rejects them. I put the condition in ON: `ON t.user_id = u.user_id AND t.status = 'success'`.

### Question 3: How do you handle missing data?

I measure it, ask why it is missing, then choose by impact: drop the rows if they are few and the value cannot be invented, impute if dropping would bias the result, or label it as "Unknown". I never overwrite the raw data, I flag what I changed, and I log every decision. In my capstone, 85 transactions had no amount, which is 0.19%, and I dropped them because a payment value cannot be invented. 90 users had no county, so I kept them as "Unknown" to avoid biasing activation rates.

**Follow-up: Why not fill the missing amounts with the median?**
It would create revenue that never happened, and the rows were under 0.2% of the data. For rainfall, where two months were invalid in one county, I did impute with the mean and documented it, because the annual total mattered.

### Question 4: Mean or median?

The mean uses every value but is pulled by extremes. The median is the middle value and resists them. For skewed data such as money or durations, I lead with the median. In my capstone, the median successful transaction was KES 679 but the mean was KES 1,201, because a few large payments stretch the right tail. The top 10% of users generated about 41% of the value, so quoting only the mean would overstate what a typical user does. When data is roughly symmetric, like my student scores (mean 72.0, median 71.7), either works.

**Follow-up: When would you prefer the mean?**
For totals and roughly symmetric data. Revenue totals are built from sums, so the mean connects directly to the total. When the two differ a lot, I show both.

### Question 5: What does a p-value mean?

A p-value is the probability of seeing a result at least as extreme as the one observed, if the null hypothesis were true. A small p-value means chance is an unlikely explanation. It is not the probability the null is true, and it says nothing about the size of the effect. So I report an effect size and an interval too. In my onboarding A/B test, conversion rose from 10.46% to 13.81%, a gain of 3.3 points with p = 0.006 and a 95% interval of about 1.0 to 5.7 points.

**Follow-up: Your p was below 0.001. Does that mean the effect is large?**
No. With thousands of users, even small effects get tiny p-values. My channel-versus-retention test had p below 0.001 but Cramer's V of only 0.13, a small to moderate effect. Users were not randomly assigned to channels, so I call it an association.

### Question 6: Sales dropped suddenly. How would you investigate?

I go from cheap checks to expensive ones. First, check the data: is the latest period incomplete, are there duplicates, did a feed load late? Second, define the drop: how big, since when, compared with what, ideally the same period last year. Third, segment by branch, product and channel to find where it is concentrated. Fourth, list causes such as price changes, stock-outs, ended promotions or outages, and check each against the data. Finally, quantify the impact and recommend an action. In the Duka data, the total hid that Mombasa fell 25% and Nakuru 27% in Q2 while Eldoret grew 50%.

**Follow-up: The drop appears only in the last week of the data. What do you check first?**
Whether that week is partial. If the data ends mid-week, the last bucket has fewer days and looks low. I compare per-day figures, or drop or label the incomplete period.

---

## Question 7: Live SQL exercise

**Task: for each channel, return the signups, the users with at least one successful transaction, and the activation percentage.** I start from `users`, because it is the population, and use a LEFT JOIN so non-transacting users stay.

```sql
SELECT u.acquisition_channel,
       COUNT(DISTINCT u.user_id)  AS signups,
       COUNT(DISTINCT t.user_id)  AS activated_users,
       ROUND(100.0 * COUNT(DISTINCT t.user_id) / COUNT(DISTINCT u.user_id), 1) AS activation_pct
FROM users u
LEFT JOIN transactions t
       ON t.user_id = u.user_id AND t.status = 'success'
GROUP BY u.acquisition_channel
ORDER BY activation_pct DESC;
```

**Why each part.** The success filter sits in ON so users with no successful payment are kept. `COUNT(DISTINCT ...)` stops users with many transactions being counted many times. `100.0` avoids integer division in SQLite.

**Two more patterns I can write from memory (simplified from `sql/queries.sql`)**

_GROUP BY with HAVING: products that fail more often than average._

```sql
SELECT product, COUNT(*) AS attempts,
       ROUND(100.0 * SUM(status = 'failed') / COUNT(*), 2) AS failure_pct
FROM transactions
GROUP BY product
HAVING 1.0 * SUM(status = 'failed') / COUNT(*)
       > (SELECT 1.0 * SUM(status = 'failed') / COUNT(*) FROM transactions);
```

`WHERE` filters rows before grouping, and `HAVING` filters the groups after.

_Window function: month-over-month growth with LAG._

```sql
SELECT txn_month, tpv_kes,
       ROUND(100.0 * (tpv_kes - LAG(tpv_kes) OVER (ORDER BY txn_month))
             / LAG(tpv_kes) OVER (ORDER BY txn_month), 1) AS mom_pct
FROM monthly;
```

A window function keeps every row and adds a calculation across related rows, unlike GROUP BY, which collapses them.

---

## Part 2: Two STAR stories

### Question 8: Tell me about a time you dealt with bad or messy data.

**Situation:** In my County Rainfall and Planting Advisory project, the raw data for Machakos had invalid entries for two months, April and September.
**Task:** Produce a reliable planting advisory for five counties without letting invalid values distort the annual total or dry-month count.
**Action:** I used `try/except ValueError` to detect the invalid entries instead of letting the code crash or skip them silently. I replaced them with the rounded mean of the valid months, 68 millimetres, documented the decision, and stored the data in a 5-by-12 NumPy array so totals were consistent.
**Result:** All five counties were covered, with Machakos at 811 millimetres a year and a November to December planting window. The project scored 89 out of 100, and flagging and documenting every change became my standard.

**Follow-up: What if your 68 mm estimate was wrong?**
It affected one month in six for one county, and it was documented, so anyone could change it. I would rerun with the highest and lowest plausible values, and if the advice changed, I would tell the reader that county's figure is uncertain.

### Question 9: Tell me about a time you received critical feedback.

**Situation:** My Week 3 assignment, a Duka sales exploration and agent data clean-up, scored 78 out of 100. The marker said required content looked missing, although it was in my files, buried deep in long files.
**Task:** Make my work easy to review and avoid losing marks that way again.
**Action:** I restructured my projects: shorter files with the main function first, one headed section per task, the answer written under each result, and numbers calculated from the data with checks so text cannot contradict outputs. I also began testing from a clean copy before submitting.
**Result:** My next assignment, Week 4, scored 94 out of 100. My capstone now re-runs end to end from three notebooks, and checks that its SQL results match an independent pandas calculation.

**Follow-up: I see a 70 on one assignment. What happened?**
My Week 5 project scored 70 out of 100. Looking back, three things were weak. I excluded 31% of transactions because they were dated before signup, and called it a logging bug without evidence. My revenue projection rested on an assumed 10,000 signups that I never tested. And I did not show how sensitive the conclusion was to those choices. In my capstone I did the opposite: I logged and reconciled every excluded row, labelled each assumption, and showed a range with a break-even point.

---

## Question 10: Do you have any questions for me?

1. What would a typical first month look like for a junior analyst here?
2. How does the team decide which analyses to prioritise?
