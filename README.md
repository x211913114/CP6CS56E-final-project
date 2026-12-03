# NorthStar Urban Mobility and Logistics - Data Analysis

A data analysis project developed as part of a university coursework assignment. The project explores urban mobility and logistics operations through structured datasets, SQL queries, data analysis and MongoDB.

## Overview

The project focuses on analysing operational and customer data within an urban mobility and logistics environment.

It uses multiple datasets covering orders, deliveries, customers, drivers, vehicles, operational hubs, incidents, complaints and application events.

The project demonstrates data management, database operations and analytical techniques through Python, SQL and MongoDB.

## Project Components

**Data Analysis**
- Explore operational and customer datasets.
- Examine delivery performance and delays.
- Analyse driver performance and delivery routes.
- Investigate customer complaints and operational incidents.

**SQL**
- Query and aggregate delivery data.
- Calculate delivery performance statistics.
- Identify routes with the highest average delays.
- Analyse driver performance.
- Create visualisations of delivery delays and dispatch patterns.

**MongoDB**
- Store delivery records as MongoDB documents.
- Perform Create, Read, Update and Delete (CRUD) operations.
- Create database indexes for selected fields.
- Use aggregation pipelines to analyse delivery routes.

## Datasets

The repository contains nine CSV datasets:

| Dataset | Description |
|---|---|
| `orders.csv` | Order and booking information |
| `deliveries.csv` | Delivery records and performance |
| `customers.csv` | Customer information and engagement metrics |
| `drivers.csv` | Driver workforce and performance data |
| `vehicles.csv` | Vehicle information and maintenance records |
| `hubs.csv` | Operational hubs and control points |
| `incidents.csv` | Operational incidents and resolutions |
| `complaints.csv` | Customer complaints and compensation |
| `app_events.csv` | Application activity and event information |

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Data analysis | Pandas |
| SQL | R, sqldf |
| NoSQL database | MongoDB |
| Database integration | PyMongo |
| Visualisation | ggplot2 |
| Development environment | Google Colab / Jupyter Notebook |

## Repository Structure

```text
da_assignment/
|-- dataset/
|   |-- app_events.csv
|   |-- complaints.csv
|   |-- customers.csv
|   |-- data_dictionary.csv
|   |-- deliveries.csv
|   |-- drivers.csv
|   |-- hubs.csv
|   |-- incidents.csv
|   |-- orders.csv
|   `-- vehicles.csv
|-- notebooks/
|   |-- mongo.ipynb
|   `-- sql.ipynb
`-- README.md

## Getting Started

### Requirements

- Python 3
- Google Colab or Jupyter Notebook
- MongoDB account and database connection
- Required Python and R packages used within the notebooks

### Notebooks

The project contains two Jupyter notebooks:

**SQL Analysis - `sql.ipynb`**

Contains SQL-based queries, data manipulation, statistical summaries and visualisations of delivery performance.

**MongoDB - `mongo.ipynb`**

Demonstrates MongoDB database connectivity, document insertion, CRUD operations, indexing and aggregation queries.

The notebooks were originally developed using Google Colab and may require adjustments to file paths and database configuration when run in another environment.

## Project Background

This project was originally developed as part of university coursework exploring data analysis, SQL and NoSQL database technologies.

The repository preserves the original coursework notebooks and datasets as part of an academic and software development portfolio.
