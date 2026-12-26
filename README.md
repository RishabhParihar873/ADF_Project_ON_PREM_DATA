# End-to-End Hybrid Airline & Flight Bookings Data Engineering Pipeline (Azure Data Factory & Logic Apps)

## 📌 Project Overview
An end-to-end hybrid ETL pipeline built on Microsoft Azure that ingests flight, airline, airport, and passenger booking data from both **on-premises/SQL databases** and **REST APIs**. The pipeline orchestrates multi-source ingestion, performs complex transformations using **ADF Mapping Data Flows** across a Medallion Architecture (Bronze, Silver, Gold), and triggers automated email alerts via **Azure Logic Apps**.

---

## 🏗️ Architecture
![Pipeline Architecture](azure-hybrid-airline-etl-pipeline/images/architecture_diagram.jpg)

---

## 🛠️ Tech Stack
* **Orchestration & Hybrid Ingestion:** Azure Data Factory (ADF Pipelines, Web Activity, Copy Activity, Self-Hosted Integration Runtime)
* **Data Transformation (Spark-backed):** ADF Mapping Data Flows (`DataTransformation` & `dataServing`)
* **Data Lake Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
* **Source Database:** On-Premises SQL Server / Azure SQL Database
* **Alerting & Monitoring:** Azure Logic Apps (Automated Gmail Notifications)

---

## 🔄 Pipeline Architecture & Workflows

### 1. Master Orchestration (`Parent Pipeline`)
* Coordinates end-to-end execution dependencies across REST API ingestion, On-Premises SQL ingestion, Silver transformation, and Gold serving layers.
* ![Parent Pipeline](azure-hybrid-airline-etl-pipeline/images/parent_pipeline.png)

### 2. Multi-Source & Dynamic Ingestion
* **REST API Ingestion (`APIIngestion`):** Calls external REST endpoints via ADF `Web` activity and lands raw JSON/CSV payloads into ADLS Gen2 (**Bronze**).
  * ![API Ingestion Pipeline](azure-hybrid-airline-etl-pipeline/images/api_ingestion_pipeline.jpg)
* **On-Premises & Dynamic SQL Ingestion (`OnPrem Ingestion` & `SQLTODataLake`):** Extracts relational tables (`DimAirline`, `DimFlight`, `DimPassenger`, `DimAirport`, `FactBookings`) dynamically into the Data Lake.
  * ![On-Premises Ingestion](azure-hybrid-airline-etl-pipeline/images/onprem_ingestion.jpg)
  * ![Dynamic Ingestion Pipeline](azure-hybrid-airline-etl-pipeline/images/dynamic_ingestion_pipeline.jpg)

### 3. Silver Layer: Data Cleansing & Standardization (`DataTransformation` Data Flow)
* Built a multi-branch **ADF Mapping Data Flow** to clean and standardize five raw entities simultaneously:
  * **Schema & Type Enforcement:** Applied `Select` and `Cast` transformations to standardize column names and cast `TicketCost` to numeric types.
  * **Data Enrichment & Filtering:** Used `Derived Column` expressions to standardize attributes (`Gender`, `Country`) and `Filter` transformations (`ageGreater25`) to enforce business rules.
  * **Upsert Handling:** Configured `Alter Row` policies to manage incremental inserts and updates into Silver sinks.
  * ![Silver Mapping Data Flow](azure-hybrid-airline-etl-pipeline/images/silver_data_flow.png)

### 4. Gold Layer: Analytical Aggregations & Star Schema (`dataServing` Data Flow)
* Joined `FactBookings` with `DimPassenger` (`PassengerJoin`) and computed business metrics (`TicketCost` aggregations by `Country` and `Airline`) for downstream reporting.
  * ![Gold Mapping Data Flow](azure-hybrid-airline-etl-pipeline/images/gold_data_flow.png)

### 5. Automated Pipeline Alerting
* Integrated **Azure Logic Apps** via webhook/API connection to send automated Gmail notifications on pipeline completion or failure.

---

## 📂 Repository Structure
```text
├── azure-hybrid-airline-etl-pipeline/
│   └── images/      # Architecture diagram and ADF pipeline/data flow execution screenshots
└── README.md        # Project documentation
```

---

## 🚀 Key Engineering Highlights
* **Hybrid Cloud Connectivity:** Bridged on-premises relational sources and external REST APIs into a centralized ADLS Gen2 Medallion lakehouse.
* **No-Code Spark Transformations:** Built scalable multi-stream ETL logic using ADF Mapping Data Flows with `Alter Row` upsert policies and schema enforcement.
* **Production Monitoring:** Automated real-time operational alerting using Azure Logic Apps integrated with ADF pipeline events.
