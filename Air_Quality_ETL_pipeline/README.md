## ArgusX - Automated MLOps Pipeline
This repository contains the automated MLOps orchestration workflow for the ArgusX air quality forecasting platform. Built on Apache Airflow, this pipeline automates scheduled model retraining and coordinates zero-downtime model updates in production.

![ArgusX MLOps DAG Execution](screenshots/1776574676886.jpeg)
*Apache Airflow DAG orchestrating automated XGBoost retraining and production hot-reload via webhooks.*

## Pipeline Architecture
The system is divided into main workflows (DAGs), designed to separate historical ingestion and real-time monitoring.

1. **Continuous Ingestion (`weather_pollution_etl`)** — Schedule: `@hourly`
   * **Extract:** Consumes real-time data from OpenWeather (OneCall API and Air Pollution API).
   * **Transform:** Calculates the Air Quality Index (AQI) and categorizes the health risk level based strictly on the cut-off points established by the NOM-172-SEMARNAT-2023 standard for pollutants such as PM2.5, PM10, O3, and CO.
   * **Load:** Performs upserts of the processed data into a PostgreSQL database hosted on AWS RDS, maintaining a clean and structured historical record.

2. **Historical Backfill (`historical_backfill_etl`)** — Schedule: `@once`
   * **Purpose:** Massive data engineering pipeline to populate the database with the historical records of the last 5 years (2021 - 2026).
   * **Sources:** OpenWeather History API (Pollution) and Open-Meteo Archive API (Weather).
   * **Optimization:** Utilizes `execute_values` and `execute_batch` from `psycopg2` to inject massive blocks of thousands of records into the database in a matter of seconds.

## Tech Stack
* **Orchestrator:** Apache Airflow (Deployed via Astronomer)
* **Database:** PostgreSQL (AWS RDS)
* **Language:** Python 3.10+
* **Key Libraries:** `requests`, `psycopg2-binary`, `pandas`