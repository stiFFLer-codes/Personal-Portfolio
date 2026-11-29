---
# drafted by Claude (29 Nov 2026), at Maitreya's request. Every word below is his to rewrite.
title: 'Slow & Steady'
context: 'independent · open source'
status: 'shipped'
stage: 'live'
statusLabel: 'Live since November 2026'
summary: 'Free, open-source preparation for three AWS certifications: 300 practice questions per exam, notes organised by the official task statements, timed mock exams and spaced review of mistakes.'
stack: ['HTML', 'CSS', 'JavaScript', 'Vercel']
order: 5
startDate: 2026-11-28
links:
  repo: 'https://github.com/stiFFLer-codes/slow-and-steady'
  live: 'https://slow-and-steady-ruddy.vercel.app/'
kind: 'study site'
---

<!-- drafted by Claude, at Maitreya's request -->

## What it is

A study site for AWS Certified Cloud Practitioner (CLF-C02), AI Practitioner (AIF-C01) and Machine Learning Engineer – Associate (MLA-C02), built from the material I prepared with for all three exams.

- 300 practice questions per exam, split across domains by the official exam weights.
- Every answer explains why it is right, names the most tempting wrong option, and shows the words in the question that point to the answer.
- Notes follow the task statements of each AWS exam guide, about five minutes per page.
- Timed mock exams; missed questions come back after one, three and seven days.

## Choices

- MLA-C01 was retired in English in September 2026, so the ML Engineer path follows MLA-C02, and original questions cover the generative AI tasks it added.
- Questions that depended on retired services were removed, and answers were rechecked after paraphrasing.
- Plain static files with no build step, no accounts and no tracking. Progress stays in the reader's browser.
- Every question has a link to report a problem, and the data is checked in CI on every pull request.
