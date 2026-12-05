# Mock Interview Reflection

## Interview details

|                       |                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| **Interviewer**       | A classmate, playing a senior analyst at a fintech company                                      |
| **Date**              | Sunday 6 December 2026                                                                          |
| **Length and format** | 20-minute interview format, run as a written, simulated session (text, not a live call)         |
| **Role practised**    | Junior Data Analyst                                                                             |
| **Material used**     | My capstone (PesaPap channel analysis), my Week 1 to 5 projects, and my own `interview_prep.md` |

## Structure of the interview

| Minutes  | Section                                         |
| -------- | ----------------------------------------------- |
| 0 to 2   | Introduction: "Tell me about yourself"          |
| 2 to 12  | Five technical questions, each with a follow-up |
| 12 to 14 | Live SQL exercise                               |
| 14 to 19 | Two behavioural questions (STAR)                |
| 19 to 20 | My questions for the interviewer                |

## Questions asked

1. Tell me about yourself.
2. What is a LEFT JOIN, and when would you use it? _Follow-up: what goes wrong if you filter the right table in WHERE?_
3. How do you handle missing data? _Follow-up: why not fill the missing amounts with the median?_
4. Mean or median? _Follow-up: when would you prefer the mean?_
5. What does a p-value mean? _Follow-up: my p was below 0.001, does that mean the effect is large?_
6. Sales dropped suddenly: how would you investigate? _Follow-up: the drop appears only in the last week of data, what do you check first?_
7. Live SQL: for each channel, return signups, users with at least one successful transaction, and the activation percentage.
8. Tell me about a time you dealt with bad or messy data. _Follow-up: what if your estimate had been wrong?_
9. Tell me about a time you received critical feedback. _Follow-up: I see a 70 on one assignment, what happened?_
10. Do you have any questions for me?

## What went well

- **Every answer was tied to a real project and a number.** The LEFT JOIN answer used the activation rate from my capstone, the mean-versus-median answer used KES 679 against KES 1,201, and the p-value answer used my onboarding A/B test (10.46% to 13.81%, p = 0.006). My prepared answers already follow the pattern the interview rewards: the point first, then an example.
- **My preparation covered the follow-ups.** The follow-ups probed exactly the weak spots I had prepared for: WHERE versus ON, why not to impute money, effect size versus significance, and partial periods in time series.
- **The SQL exercise matched work I have done.** The model query uses a LEFT JOIN with the success condition in ON, `COUNT(DISTINCT ...)` and `100.0` to avoid integer division. I traced each clause back to my own activation-rate query in `sql/queries.sql` and can explain why it is there.
- **Accuracy was strong.** The interviewer's scorecard gave accuracy 5 out of 5, because definitions and numbers matched my repositories.

## What I will improve

1. **Answer length.** The scorecard gave timing 3 out of 5. My prepared p-value answer with its follow-up is about 215 words, and each STAR story is about 190 words, which puts them at the 90-second limit with no margin. I will cut each to about 130 words and keep the extra detail for follow-ups.
2. **STAR results need more than a grade.** My feedback story ends with 94 out of 100, which shows the outcome but not what changed in my work. I will add the concrete result: my capstone re-runs from three notebooks and checks that SQL and pandas agree.
3. **The lowest-grade question.** The simulated interviewer asked about a 70 on one assignment, and that is the question I am least ready for. I have a three-part structure but not a specific answer. I will write it from the marker's feedback.
4. **Writing SQL from memory.** I recognised every clause, but recognising is not writing. I need to write a join with GROUP BY and HAVING, and a window function, without looking at my own queries.
5. **A real person and real pressure.** A written simulation has no interruptions, no nerves and no body language. The interview I most need is a live one with a classmate.

## Feedback from the interviewer (simulated scorecard)

| Criterion     | Score (1 to 5) | Comment                                                         |
| ------------- | -------------- | --------------------------------------------------------------- |
| Clarity       | 4              | Plain language, with one jargon-heavy moment on the p-value     |
| Accuracy      | 5              | Definitions and numbers correct and consistent                  |
| Structure     | 4              | Point first, then example; STAR results need a number each time |
| Real examples | 5              | Every answer tied to a real project                             |
| Timing        | 3              | The p-value and STAR answers ran long                           |
| Confidence    | 4              | Steady pace; pause rather than fill silence                     |

## Practice plan (7 to 20 December 2026)

| When                         | Practice                                                                                                                                                | How I will know it worked                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Mon 7 Dec                    | Write a three-part answer (what the marker flagged, what I learned, what I changed) for my 70-out-of-100 assignment, then rehearse it three times aloud | I can say it in under 60 seconds without notes                              |
| 7 to 9 Dec, 20 minutes daily | Record myself answering the five technical questions on my phone and replay them                                                                        | At least four of five answers land between 90 and 120 seconds with no notes |
| 7 to 14 Dec, daily           | Write two queries from memory in SQLite on my capstone database: one JOIN with GROUP BY and HAVING, one window function                                 | Each takes under 5 minutes and runs without a syntax error by day 7         |
| By Wed 9 Dec                 | Live 20-minute mock interview with a classmate, using the same question list, who scores me on the six criteria above                                   | I reach timing 4 or higher and keep accuracy at 5                           |
| 14 to 20 Dec                 | A second live mock with a different person or a mentor                                                                                                  | My scores improve on my weakest criterion from the first session            |
| Before any real interview    | Rehearse the 60-second introduction and both STAR stories                                                                                               | I can deliver each from memory in under two minutes                         |

## What I take away

Knowing the answer is not enough: an interview rewards a short answer that starts with the point and proves it with one real example. My projects give me that evidence, and the work left is delivery: shorter answers, a specific answer about my lowest grade, and live practice with another person.
