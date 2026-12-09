# Mock interview reflection

## Who and when

- **Interviewer:** a data analyst colleague
- **Date and time:** Tuesday, 8 December 2026, 11:40 AM to 12:00 PM EAT (20 minutes)
- **Format:** Google Meet video call; role: Junior Data Analyst
- **Questions asked:** the five technical questions in `interview_prep.md` (LEFT JOIN vs INNER JOIN, missing data, mean vs median, p-values, a sudden sales drop), one follow-up on sanity checks after a join, and both STAR stories (PesaPap data validation, Flockr delivery).

## What went well

- **Clear explanations without jargon.** I described a p-value as a "surprise meter" next to effect size and confidence intervals, and framed the post-join check around catching a `WHERE` clause that silently removes rows versus a join that multiplies them.
- **Structured answer on the sales drop.** I ruled out a broken data pipeline first, then sliced by platform (iOS vs web) and payment method, then checked funnel drop-off. It fitted in about 60 seconds and sounded practical.
- **STAR stories tied to results.** PesaPap showed catching pre-signup timestamps and duplicates and ending with a channel-reallocation recommendation (estimated KES 97K to 193K a year in my capstone). Flockr went from field research to 1,012 users and 266 active listings in 8 months.

## What I will improve

- **Use my own numbers in technical answers.** On the join, mean vs median and p-value questions I gave generic e-commerce examples instead of my capstone figures (mean KES 1,370 vs median KES 810; 66% vs 16% retention).
- **Tighten long answers.** The missing-data answer (about 95 seconds) and the PesaPap story (about 100 seconds) ran over a minute. I will cut the set-up and keep every metric.
- **Link product work back to analysis.** End the Flockr story with one sentence on defining the business question before writing SQL.

## Practice plan

| When | What I will practise | How I will know it improved |
|---|---|---|
| This week | Re-record the join, mean vs median and p-value answers using my capstone numbers | Each answer is under a minute and quotes at least one project figure |
| This week | Trim the missing-data answer and the PesaPap story with a timer | Missing-data answer about 60 seconds; PesaPap story under 90 seconds |
| Next two weeks | Two more mock interviews with different people, new questions (window functions, a case study) | Feedback is better than this round; fewer overruns |
| Ongoing | One SQL problem a day, explained aloud | I write a join and a window function without notes |
