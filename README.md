# EventFlow: Real-Time Data Streaming with Azure Databricks

## Overview
EventFlow is a real-time data engineering project that ingests streaming data from **Azure Event Hubs**, processes it in **Azure Databricks** using the **medallion architecture (bronze, silver, gold layers)**, and visualizes results in **Power BI**. The project highlights secure data ingestion, transformation, governance, and reporting.

## Tech Stack
- Azure Databricks (PySpark, Unity Catalog)  
- Azure Event Hubs  
- Azure Storage  
- Power BI  
- Python & Spark Structured Streaming  

## Features
- Real-time ingestion of events from Event Hubs.  
- Data transformation across bronze, silver, and gold layers.  
- Governance and access control using Unity Catalog.  
- Power BI dashboards for real-time reporting and insights.  

## Repository Contents
- `eventflow_pipeline.ipynb`: Databricks notebook for streaming transformations.  
- `data.txt`: Sample data for testing.  
- `solution_architecture.png`: High-level architecture diagram.  

## Use Cases
- IoT monitoring  
- Clickstream analytics  
- Real-time reporting  