# Interview preparation

Each answer takes about a minute aloud. Examples come from my PLP projects (synthetic data).

## Part 1: Technical questions

**1. LEFT JOIN vs INNER JOIN?** A LEFT JOIN keeps every row from the left table and fills missing matches with `NULL`; an INNER JOIN keeps only matches. I use LEFT JOIN when the question includes rows with no activity. In PesaPap, starting from `users` and left-joining `transactions` kept the users who never transacted; an inner join would have dropped them and made activation look better. After any join I check the row count, since a non-unique key multiplies rows.

**2. Handling missing data?** First ask why it is missing, then quantify it, then choose: drop, fill or leave, and write down the reason. I drop only rows that cannot be used (duplicates, orphans), fill only with a sensible estimate, and never invent the measure itself. In my capstone, transactions with no amount were flagged and left out of value totals, because filling in money would create revenue that never existed. I always add a flag column and report how many rows were affected.

**3. Mean or median?** The mean is pulled by extremes; the median is the typical case. For skewed data such as money I report the median for "typical" and the mean for totals. In my capstone data the mean transaction was about KES 1,370 but the median only KES 810, so quoting the mean would overstate what most users do.

**4. What is a p-value?** The probability of a result at least this extreme if the null hypothesis were true. Below 0.05 we reject the null. It is not the probability the null is true, and it says nothing about effect size. Referral retained 66% of users at month 3 against 16% for Paid Social, p < 0.001; I also report the gap (50 points, 95% CI 46 to 54).

**5. Sales dropped suddenly: how do you investigate?** (1) Check the data: is it a pipeline or definition problem? (2) Size and timing, and compare with last year. (3) Break down by product, region, channel and new vs returning customers. (4) Volume or value: fewer orders, or smaller baskets? (5) Look for causes: price, stock-outs, ended campaigns, outages, payment failures. (6) Report what is known, what is not, and the next check.

## Part 2: Behavioural stories (STAR)

**Story 1: a problem in the data.**
- **Situation:** In a PLP project I was the growth analyst for PesaPap, with 12,000 transactions and a request for a KPI scorecard and an A/B test recommendation.
- **Task:** Give the Head of Growth numbers they could trust.
- **Action:** Before building any KPI I validated the data and found 3,737 transactions (31%) dated before the user's signup, which is impossible. I quantified it by user and month, decided to exclude those rows through a reusable SQL view, and cross-checked in pandas.
- **Result:** KPIs used valid data only and the memo stated the issue and its effect. It also explained why early growth looked like +300%: a signup ramp-up, not changed behaviour. I now start every analysis with validation.

**Story 2: concept to release with a real client.**
- **Situation:** At Craft Silicon Payments I led Flockr, a livestock trading platform for Kenya, as product designer and Android developer.
- **Task:** Learn what farmers and traders need, win client approval, and ship a working app with M-Pesa payments.
- **Action:** I began with field research, designed the logo, brand kit and Figma prototypes, secured client approval, then built the app in Kotlin with a PHP and MySQL backend and M-Pesa integration.
- **Result:** Concept to release in 8 months; 1,012 registered users and 266 active listings. It taught me to confirm the problem with users first, the same habit I use in data work.
