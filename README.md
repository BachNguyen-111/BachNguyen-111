# Hi, I'm Viet Bach Nguyen

I'm a Business Analytics student at George Mason University (B.S., May 2028) looking for data analyst, BI and analytics engineering internships for summer 2027. I like the part of data work where you make the numbers reliable enough that people can make decisions with them.

**Tools:** SQL Server (T-SQL) · dbt · Databricks (Unity Catalog) · DuckDB · Power BI (DAX) · Python · Git · GitHub Actions

## Projects

| Project | What it is |
|---|---|
| [dbt + Databricks job postings warehouse](https://github.com/BachNguyen-111/dbt-databricks-pipeline) | v2 of my job postings pipeline, rebuilt on Databricks with Unity Catalog and separate dev and prod catalogs. dbt turns 843K raw postings and 3.3M job–skill rows into a star schema (fact, two dimensions and a bridge table), with an incremental fact table, an SCD Type 2 snapshot backfilled with a year of history, salary-parsing macros, a 1,422-row skill seed and 19 tests. The [dbt docs](https://bachnguyen-111.github.io/dbt-databricks-pipeline/) are on GitHub Pages. |
| [dbt + DuckDB job postings pipeline](https://github.com/BachNguyen-111/dbt-duckdb-pipeline) | v1 of the same pipeline: dbt over 840K tech job postings in a local DuckDB file, with a cleaning view, three mart tables and data tests. GitHub Actions rebuilds it on every push and once a week, publishes the DuckDB warehouse to Releases and deploys the [dbt docs](https://bachnguyen-111.github.io/dbt-duckdb-pipeline/) to GitHub Pages. |
| [Olist e-commerce analysis](https://github.com/BachNguyen-111/olist-ecommerce-analysis) | SQL Server and Power BI analysis of 96K orders. Late orders are 6.7% of reviews but 32.5% of 1–2 star reviews, and I traced the delay to carriers on long cross-state routes. |
| [Olist data warehouse](https://github.com/BachNguyen-111/olist-data-warehouse) | Bronze/Silver/Gold warehouse for the same data, with two fact tables at different grains. It reproduces the analysis totals exactly: 96,478 orders and R$15,419,773.75 in revenue. |
| [SQL data warehouse with SCD Type 2](https://github.com/BachNguyen-111/sql-dwh-scd2-sales-mart) | Course warehouse on CRM/ERP sales data, with a Gold layer I designed myself: SCD Type 2 product history, change detection and loads that roll back on failure. |

## Contact

[LinkedIn](https://www.linkedin.com/in/viet-bach-nguyen-4850a1341/) · [bahcday@gmail.com](mailto:bahcday@gmail.com)
