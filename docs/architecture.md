# Architecture

## Overview

A batch lakehouse pipeline that pulls public FDA drug adverse-event data,
lands it in S3, processes it through a Bronze/Silver/Gold medallion
architecture in Databricks, adds a small AI enrichment step, and serves the
result through two dashboards. See `problem_statement.md` for the question
this architecture is built to answer.

## Pipeline stages

1. **openFDA API** — source of adverse-event reports. Pulled incrementally
   by report date via a Python extractor.
2. **AWS S3 (raw / bronze landing zone)** — raw JSON lands here, partitioned
   by ingest date. This is the only AWS compute/storage cost surface in the
   project, and it stays within the free tier at this data volume.
3. **Apache Airflow** — orchestrates the whole pipeline: triggers the
   extractor, triggers each Databricks job, runs data-quality checks, and
   alerts on failure. Run locally via Docker — not AWS Managed Airflow
   (MWAA), which is not free tier.
4. **Databricks Free Edition (PySpark + Delta Lake)**
   - **Bronze** — raw data loaded as-is from S3, schema-on-read, plus
     ingestion metadata columns.
   - **Silver** — cleaned, deduplicated, typed, conformed. Malformed
     records are quarantined, not silently dropped.
   - **Gold** — a small star schema (`fact_adverse_event`, `dim_drug`,
     `dim_reaction`, `dim_outcome`, `dim_date`) built to answer the
     problem statement directly.
5. **AI enrichment** — a severity classification or narrative
   summarization step on top of Silver/Gold, run either as a local
   open-source model (free) or a capped, budget-alarmed LLM call.
6. **Serving layer**
   - Databricks SQL dashboard, built directly on Gold tables.
   - A public Streamlit app (Streamlit Community Cloud, free) reading an
     exported Gold snapshot, so the project is viewable without a
     Databricks login.

## Cross-cutting concerns

- **Data quality**: Great Expectations suite or Delta CHECK constraints,
  gating the Silver→Gold step — a failed check fails the pipeline run.
- **CI**: GitHub Actions runs lint + pytest on every push/PR against the
  transformation code.
- **IaC (stretch)**: Terraform for the S3 bucket + IAM role, for
  reproducible provisioning.
- **Security**: least-privilege IAM role scoped to one S3 bucket; no root
  credentials anywhere in code; secrets via environment variables, never
  committed.
- **Cost control**: AWS Budget alerts at $1 and $5; all heavy compute
  stays inside Databricks Free Edition, which cannot bill.

## Diagram

See the architecture diagram in the project README (exported from the
planning conversation) for the visual version of the flow above.


