# Uber Data Engineering Pipeline 

An end-to-end data engineering project that processes Uber trip data using Python, SQL, and Google Cloud Platform. The pipeline transforms raw CSV data into structured fact and dimension tables for analytical querying.

## Project Overview

The project demonstrates an ETL workflow for ingesting, transforming, storing, and analyzing Uber trip data.

### Architecture

![Project Architecture](architecture.jpg)

### Tech Stack

- **Python** – Data processing and transformation
- **Jupyter Notebook** – ETL pipeline development
- **Pandas** – Data manipulation
- **Google BigQuery** – Data warehousing and analytics
- **Google Cloud Storage** – CSV data storage
- **SQL** – Analytical queries and data modeling

## Pipeline Workflow

1. **Data Ingestion:** Load Uber trip data from CSV files.
2. **Data Transformation:** Clean and process data using Python and Pandas.
3. **Data Modeling:** Create fact and dimension tables.
4. **Data Storage:** Store structured tables in Google BigQuery.
5. **Cloud Storage:** Store CSV files in Google Cloud Storage.
6. **Analytics:** Join fact and dimension tables using SQL to generate an analytics-ready dataset.

## Project Structure

```text
uber-data-engineering-pipeline/
│
├── Uber Data Pipeline (Fixed Version).ipynb
├── Uber Data Pipeline (Video Version).ipynb
├── analytics_query.sql
├── architecture.jpg
├── data_model.jpeg
├── commands.txt
└── README.md
```

## Setup

1. Clone the repository:

```bash
git clone https://github.com/07yashbhoite/uber-data-engineering-pipeline.git
```

2. Navigate to the project directory:

```bash
cd uber-data-engineering-pipeline
```

3. Install dependencies:

```bash
pip install pandas google-cloud-bigquery
```

4. Configure Google Cloud credentials and BigQuery access.

5. Open the Jupyter Notebook and execute the pipeline.

## Analytics

The SQL script `analytics_query.sql` combines the fact table with dimension tables to generate a consolidated analytics table containing trip details, passenger information, locations, payment types, and fare information.

## Key Learnings

- Understanding ETL pipeline architecture.
- Working with cloud-based data warehouses.
- Implementing fact and dimension table modeling.
- Processing structured datasets using Python and SQL.
- Integrating Google Cloud services for data engineering.
