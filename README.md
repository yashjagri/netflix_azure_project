# Netflix End-to-End Azure Data Engineering Project

This project demonstrates a complete, real-world data engineering solution using the Azure cloud platform and Databricks. It processes Netflix movies and TV show data, building dynamic, parameterized pipelines with modern tools and best practices.

## 🚀 Project Highlights

* **End-to-End Pipeline:** Build dynamic, parameterized data pipelines from ingestion to transformation and storage.
* **Modern Technologies:** Gain hands-on experience with in-demand tools like **Azure Data Factory**, **Azure Databricks**, **AutoLoader**, and **Delta Live Tables**.
* **Real-World Scenarios:** Tackle challenges like incremental data loading, data validation, and orchestrating complex workflows.
* **Medallion Architecture:** Implement the Bronze, Silver, and Gold layers for a structured and scalable data platform.
* **Dynamic Notebooks:** Move beyond static scripts by creating parameterized Databricks notebooks using workflow activities like loops and conditional logic.

---

## 🏛️ Architecture Overview

This project follows a modern data architecture pattern:

1.  **Data Ingestion:**
    * **Azure Data Factory (ADF):** Pulls lookup data (directors, cast, countries, etc.) from a **GitHub** repository. The pipeline is designed to be dynamic, parameterized, and includes data validation steps.
    * **Azure Databricks with AutoLoader:** Incrementally ingests the main Netflix titles data from Azure Data Lake Storage, ensuring efficient processing of new data files.

2.  **Data Storage (Azure Data Lake Storage Gen2):**
    * **Raw Zone:** Stores the initial, incrementally loaded data.
    * **Bronze Layer:** Contains the raw, untransformed data ingested from the sources.
    * **Silver Layer:** Stores cleaned and transformed data.
    * **Gold Layer:** The final, aggregated layer ready for analytics, built using **Delta Live Tables**.

3.  **Data Transformation:**
    * **Azure Databricks:** Used as the primary tool for transformations with PySpark.
    * **Databricks Workflows:** Orchestrates the execution of dynamic, parameterized notebooks, using activities like `For Each` and `If/Else` conditions to control the flow.

4.  **Serving & Reporting:**
    * **Azure Synapse Analytics (Optional):** The gold layer data can be pushed to Synapse to create a data warehouse replica.
    * **Power BI:** Connects to the gold layer for reporting and visualization.



---

## 📊 Data Source

* The dataset is based on **Netflix Movies and TV Shows**, sourced from a public Tableau dataset and made available on Kaggle.
* The data is split into multiple files:
    * A main file with master data (titles, release year, rating, etc.).
    * Several lookup files (directors, countries, cast, categories).
* All necessary data files are available in the project's **GitHub repository**.

---

## 📋 Prerequisites

* A laptop/PC with a stable internet connection.
* An **Azure Account** (a free account can be created).
* Excitement to build a real-world data solution! 💡

---

## 🛠️ Azure Setup Steps

1.  **Create a Free Azure Account:**
    * Navigate to the Azure website and sign up for a free account, which includes a $200 credit for the first 30 days.
2.  **Create a Resource Group:**
    * A container to hold all the resources for this project (e.g., `RG-Netflix-Project`).
3.  **Create a Storage Account (Azure Data Lake Gen2):**
    * Name it uniquely (e.g., `netflixprojectdatalake<yourinitials>`).
    * Enable the **Hierarchical namespace** option to create a data lake.
    * Create four containers: `raw`, `bronze`, `silver`, and `gold`.
4.  **Create an Azure Data Factory (ADF):**
    * Provision a new ADF resource (e.g., `ADF-Netflix-Project`). This will be the primary orchestration tool for ingestion.
