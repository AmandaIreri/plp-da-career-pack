# Interview preparation

Answers are written to be said aloud in about a minute each. Examples come from my own PLP projects (the datasets are synthetic).

## Part 1: Five technical questions

### 1. Explain a LEFT JOIN. When would you use it instead of an INNER JOIN?
A LEFT JOIN returns every row from the left table and the matching rows from the right table; where there is no match, the right-hand columns are `NULL`. An INNER JOIN returns only rows that match in both tables.

I use a LEFT JOIN when the question is about the left table as a whole, including rows with no activity. In my PesaPap project I wanted to know how many registered users never made a valid transaction. Starting from `users` and left-joining `transactions` kept those users (with `NULL` transactions); an inner join would have silently dropped them and made activation look better than it was. After any join I check the row count, because a join on a non-unique key can multiply rows and inflate totals.

### 2. How do you handle missing data?
First I ask **why** it is missing, because the answer decides the treatment. Then I quantify how much is missing and in which columns, and choose between dropping, filling or leaving it, writing down the reason.
- I drop rows only when they cannot be used or attributed (for example duplicates, or transactions whose user does not exist).
- I fill values only when a sensible estimate exists (for example a median by group for a numeric field that is not the measure itself).
- I never invent the thing I am measuring. In my capstone, transactions with a missing amount were flagged and left out of value totals, because filling in money would have created revenue that never existed.
I always add a flag column and report how many rows were affected, so a reader can see the impact. A related lesson from the course: a blank region in one dataset actually meant "online", and deleting those rows would have wrongly shown online sales as zero.

### 3. Mean versus median: when do you use each?
The mean is the arithmetic average and is sensitive to extreme values; the median is the middle value and is robust to them. For roughly symmetric data they are close, and either works. For skewed data, such as money amounts, I report the median for the "typical" case and the mean when I need the total or average cost.
Example: in my capstone data the mean transaction was about KES 1,370 but the median only about KES 810, because a few large payments pull the mean up. Saying "the typical transaction is KES 1,370" would overstate what most users do.

### 4. What is a p-value?
A p-value is the probability of seeing a result at least as extreme as the one in the data **if the null hypothesis were true**. A small p-value (usually below 0.05) means the data would be surprising under "no difference", so we reject the null. It is **not** the probability that the null is true, and it says nothing about how big or important the effect is.
Example: comparing three-month retention of Referral users (66%) with Paid Social users (16%) gave p < 0.001, so such a gap would almost never happen by chance if the channels were equal. I always report the size of the difference and its confidence interval alongside the p-value (here 50 points, 95% CI 46 to 54).

### 5. Sales dropped suddenly. How would you investigate?
1. **Check the data first.** Is the drop real or a pipeline problem: a missing day, duplicate or late data, a changed definition, a broken tracking tag? Compare with another source such as finance.
2. **Size and timing.** How big is it, when exactly did it start, and is it sudden or gradual? Compare with the same period last year to rule out seasonality.
3. **Break it down.** Split by product, region, channel, customer segment and new versus returning customers. A drop concentrated in one slice points to the cause; a drop spread evenly points to something general.
4. **Separate volume from value.** Fewer orders, or the same orders at a lower price or basket size?
5. **Look for causes.** Price changes, stock-outs, a campaign that ended, a competitor, an app release, an outage, payment failures.
6. **Report and recommend.** State what is known, what is not, and the next check, with a clear owner.

## Part 2: Two behavioural stories (STAR)

### Story 1: Finding a problem in the data before it reached the report
**Situation.** During a PLP project I was the growth analyst for PesaPap, a mobile-money start-up, with a dataset of 12,000 transactions and a request for a KPI scorecard and an A/B test recommendation.
**Task.** Deliver numbers the Head of Growth could trust before building any KPI.
**Action.** Before computing KPIs I validated the data and found that 3,737 transactions (31%) were dated before the user's signup date, which is impossible. I quantified the problem by user and by month, considered whether the signup date or the transaction date was wrong, and decided to exclude those rows through a reusable SQL view, so every query used the same rule. I wrote down the decision and its effect, and checked it with a second calculation in pandas.
**Result.** The KPIs were built on valid data only, and the memo stated the issue as a caveat with the estimated effect on totals, so nobody would act on inflated numbers. It also changed one conclusion: month-over-month growth looked like +300% early on, which I could explain as a signup ramp-up rather than real change in user behaviour. I now start every analysis with validation.

### Story 2: Taking a product from concept to release with a real client
**Situation.** At Craft Silicon Payments I was asked to lead Flockr, a livestock management and trading platform for Kenya, as both the product designer and the Android developer.
**Task.** Understand what farmers and traders really needed, get client approval for the design, and deliver a working app with M-Pesa payments.
**Action.** I started with field research rather than assumptions, designed the logo, brand kit and Figma prototypes, and presented them to secure client approval before writing code. I then built the app in Kotlin with a PHP and MySQL backend and integrated M-Pesa payments.
**Result.** The platform went from concept to release in 8 months and has 1,012 registered users and 266 active listings. The experience taught me to confirm the problem with users first, which is the same habit I bring to data work: define the question and the decision before opening the data.
