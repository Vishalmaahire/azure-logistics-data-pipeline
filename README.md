# 🚚 Azure Logistics Data Pipeline

This project demonstrates an end-to-end data pipeline built on **Azure Data Engineering Stack** using the **Medallion Architecture**.

---

## 💡 Problem Statement

A logistics company wants to process cargo shipping data from CSV files, clean it using Databricks, store it in a Lakehouse, and visualize key metrics.

---

## 🏗️ Architecture

- Bronze: Raw CSV from Azure Data Lake
- Silver: Cleaned using Databricks (PySpark)
- Gold: Aggregated for reporting (Synapse or Power BI)

---

## 🔧 Tech Stack

- Azure Data Factory (for orchestration)
- Azure Data Lake Gen2 (for storage)
- Azure Databricks (for transformation)
- Azure Synapse Analytics (for reporting)

---

## 📁 Project Structure

azure-logistics-data-pipeline/
├── source_data/
│   └── sample_cargo.csv
├── scripts/
│   └── databricks_etl.py
├── pipeline_design/
│   └── ADF_pipeline.json
├── docs/
│   └── architecture.png
└── README.md

---

## 🚀 How It Works

1. **ADF** copies raw files to `bronze` layer
2. **Databricks** processes data and writes to `silver`
3. Aggregated data stored in `gold` for visualization

---

## 📊 Sample Metrics

- Cargo volume per region
- Average delivery time
- Delay percentages
