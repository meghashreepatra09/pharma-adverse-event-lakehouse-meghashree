# Problem statement

## The question

Which drug/reaction combinations show a rising rate of serious outcomes
(hospitalization, disability, death) over time, and does that trend differ
by patient age group?

## Why this question

- It's answerable with a single public data source (openFDA Drug Adverse
  Event API), so the project doesn't depend on data we can't get for free.
- It requires real transformation work — not just "load a CSV and chart
  it" — because "serious outcome rate over time by drug/reaction/age" needs
  cleaning, deduplication, dimensional modeling, and time-based aggregation.
- It's the kind of question a pharmacovigilance or drug-safety analytics
  team would actually ask, which makes the project read as domain-relevant
  rather than a generic tutorial.

## Data source

**openFDA Drug Adverse Event API** — https://open.fda.gov/apis/drug/event/
- Public, free, no API key required at this project's request volume.
- Each record includes: drug name(s), reaction(s), patient age/sex,
  seriousness flags (hospitalization, disability, death, life-threatening),
  report date, and reporter/manufacturer info.
- Updated regularly, so the pipeline can be run incrementally over time
  rather than as a one-off historical load.

## What "done" looks like

A Gold-layer table (or small set of tables) that can answer:
1. For a given drug (or drug class), what's the trend in serious-outcome
   rate over the last N reporting periods?
2. Which drug/reaction pairs have the steepest recent increase in serious
   outcomes?
3. Does the trend differ meaningfully across age groups (e.g. pediatric vs.
   adult vs. elderly)?

Answered via a dashboard (Databricks SQL + a public Streamlit app), not
just a notebook — so the answer is browsable, not something only I can see.

## Explicit non-goals (for v1)

- Not attempting causal inference (adverse event reports are not proof a
  drug caused the reaction — this is a known limitation of FAERS-style
  data and will be called out in the README).
- Not covering every drug in the dataset — scoping to a manageable subset
  (e.g. a handful of drug classes) keeps the project achievable on
  free-tier compute and a part-time schedule.
- Not real-time — this is a batch pipeline, run on a schedule (e.g. daily
  or weekly), which matches how openFDA data is actually updated.
