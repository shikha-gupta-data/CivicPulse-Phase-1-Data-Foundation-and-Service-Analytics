# Design Document

## Tables

- **Raw table** — Stores incoming request records before validation. (Exact table name and columns to be confirmed.)
- **Rejects table** — Stores records that fail validation, along with their row-check reason codes. (Exact table name and columns to be confirmed.)
- **Run log table** — Records each pipeline run and its execution status. (Exact table name and columns to be confirmed.)
- **Fact table(s)** — Stores validated business/request facts for analysis. (Exact table name(s) and columns to be confirmed.)
- **Dimension table(s)** — Stores descriptive reference data used by the fact table(s). (Exact table name(s) and columns to be confirmed.)
- **Daily table(s)** — Stores daily-level aggregated data for reporting. (Exact table name(s) and columns to be confirmed.)
