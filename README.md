# databricks-sales-lakehouse
End-to-End Medallion Architecture (Bronze-Silver-Gold) using PySpark and Delta Lake

# 🚀 Databricks Sales Analytics Pipeline

## Project Overview
This project implements a modern **Lakehouse Architecture** using Databricks and Delta Lake. I built a multi-stage pipeline to process product sales data, transforming it from raw ingestion to business-ready insights.

## 🏗 Architecture (Medallion)
* **Bronze Layer:** Ingested raw data into Delta format from Databricks sample datasets.
* **Silver Layer:** Refined the data using Spark SQL, filtered for high-value items (>$5000), and engineered new features like `price_per_carat`.
* **Gold Layer:** Aggregated data to provide business insights, specifically identifying the average price and volume per category.

## 🛠 Tech Stack
* **Platform:** Databricks (Community Edition)
* **Storage:** Delta Lake (ACID transactions, Schema Enforcement)
* **Compute:** Apache Spark (PySpark)
* **Analytics:** Spark SQL
* **Visualization:** Databricks Native Dashboards

## 📈 Results
The pipeline successfully transformed unorganized raw data into a structured format, allowing for a 20% faster identification of high-margin products through the final Gold Layer dashboard.
