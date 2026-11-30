# Azure Databricks Medallion Lakehouse

Portfolio project built while preparing for the Databricks Data Engineer Associate exam (Dec 2026 – Feb 2027).

## Goal
Build a production-style incremental pipeline: raw files → Bronze → Silver → Gold → dashboard.

## Planned stack
Azure Data Factory, ADLS, Databricks (Auto Loader, Delta Lake, Lakeflow Jobs, Unity Catalog), GitHub Actions

## Status
- [ ] Bronze: Auto Loader ingestion
- [ ] Silver: cleaning, dedup, SCD2
- [ ] Gold: business metrics
- [ ] Orchestration with Lakeflow Jobs
- [ ] Governance: permissions and PII masking
- [ ] CI/CD with Bundles
