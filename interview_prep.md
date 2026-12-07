# Junior data analyst interview preparation

ADEN AHMED MOHAMED, PLP cohort 1M DEVIS.

These are practice answers grounded in my portfolio. I will use my own words
and adjust each first-person story to reflect what I personally did and can explain.

## Five technical questions

### 1. Explain a LEFT JOIN

A LEFT JOIN keeps every row from the table on the left. It adds matching columns
from the right-hand table and uses NULL where no match exists. For example, I
would keep every registered user and join their payments to find inactive users.
I check the grain and join keys first: several matching rows on the right can
multiply rows, so a join does not guarantee one output row per customer.

```sql
SELECT u.user_id, COUNT(t.txn_id) AS payment_count
FROM users AS u
LEFT JOIN valid_transactions AS t ON t.user_id = u.user_id
GROUP BY u.user_id;
```

`COUNT(t.txn_id)` returns zero for a user without payments; `COUNT(*)` would still
count their unmatched left-hand row.

### 2. How do you handle missing data?

First I count missing values and check which fields, periods and groups are
affected. I investigate whether missingness is expected or indicates a source
problem. I choose a treatment based on the question: retain and flag, exclude
from a specific calculation, or impute when there is a defensible method. I keep
the raw data and log the decision. In PesaPulse, a missing financial amount did
not erase evidence of activity on a valid date, but it was excluded from value
measures. I did not invent spending by filling it with a median.

### 3. When would you use the median instead of the mean?

The mean uses every value and can be pulled by unusually large observations.
The median is the middle value, so I lead with it for strongly skewed incomes
or payment amounts. For 10, 20, 30 and 1,000, the mean is 265 and the median
is 25. I also report spread, such as the IQR, because an average alone hides
variation. I choose the measure to answer the stakeholder's question.

### 4. What does a p-value mean?

A p-value is the probability, assuming the null hypothesis and test model,
of a result at least as extreme as the one observed. It is not the probability
that the null hypothesis is true. I report the effect size and confidence
interval alongside it. In the synthetic PesaPap experiment, the estimated
conversion difference was 3.34 percentage points with p=0.00517, but an allocation
imbalance still required investigation before rollout. Significance does not
establish profit or remove data-quality concerns.

### 5. How would you investigate a sudden sales drop?

I first verify the metric, refresh status and date coverage. A partial month,
failed import or changed definition can look like a real decline. I compare
equivalent periods and reconcile totals to the source. Then I split revenue
into order count and average order value, and segment by branch, product and
channel. I check returns, stock availability, price changes and campaigns with
the business team. I report confirmed patterns separately from explanations
that need more evidence, then propose a measurable follow-up.

## Two STAR practice stories

### Story 1: Handling unreliable data before analysis

**Situation:** In the synthetic PesaPap project, the growth team needed KPIs and
an onboarding recommendation from 12,000 payment records and 3,000 users.

**Task:** Ensure the behavioural analysis used a defensible transaction population.

**Action:** I checked payment dates against signup dates with SQL and pandas,
preserved the raw tables, and used a validated view to quarantine pre-signup
payments. I documented denominators and kept all experiment assignments for
the intention-to-treat comparison.

**Result:** The checks identified 3,737 pre-signup payments, or 31.14% of the
extract, leaving 8,263 payments for behavioural analysis. The project made this
synthetic-data limitation explicit instead of silently changing dates.

**Follow-up to practise:** Why did you not move signup dates backwards? Because
the extract did not establish which field was wrong, and that would invent history.

### Story 2: Changing a recommendation when the evidence disagrees

**Situation:** My PesaPulse capstone asked whether a prior-rhythm rule could
improve on a fixed inactivity cutoff in historical financial diaries.

**Task:** Compare the methods fairly and give a useful recommendation even if
the original idea did not perform better.

**Action:** I separated 90 days of prior history from a 60-day outcome window,
used distinct activity days, checked observation coverage, and compared the
rules on the same eligible households. I used an exact paired McNemar test and
a household bootstrap, and suppressed small public outcome cells.

**Result:** Among 176 eligible households, the fixed-30 rule flagged 40 returning
households and the rhythm rule flagged 59 returning households. The extra 19
flags did not improve the comparison. I recommended validating recent provider
data rather than deploying the more complex rule. The KES 190 contact-cost
example was labelled an assumption, not an observed saving.

**Follow-up to practise:** Does this prove that outreach is useless? No. No
outreach experiment was run, and diary return is not confirmed provider loyalty.

## Sources for project figures

- [PesaPulse capstone](https://github.com/adenahmedm87/plp-capstone-b-aden-mohamed)
- [PesaPap synthetic experiment](https://github.com/adenahmedm87/plp-da-a7-pesapap-growth-analytics)
- [Student EDA and retail reporting](https://github.com/adenahmedm87/plp-da-a4-student-eda-and-board-report)
