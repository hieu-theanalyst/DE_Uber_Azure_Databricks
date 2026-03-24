# Uber Real-Time Data Engineering Project

A comprehensive data engineering pipeline that simulates Uber ride data generation, real-time streaming, and data warehousing using modern cloud technologies.

## Overview

This project demonstrates a complete end-to-end data engineering solution for processing Uber ride data in real-time. It includes:

- **Data Generation**: Simulated ride booking system with realistic data
- **Real-time Streaming**: Event-driven architecture using Azure Event Hubs
- **Data Lake Processing**: Bronze and Silver layer transformations in Databricks
- **Data Warehousing**: Dimensional modeling with slowly changing dimensions

## Architecture

```
Web App (FastAPI) → Azure Event Hubs → Databricks (Bronze Layer) → Silver Layer → Dimension Tables
```

## Components

### 1. Ride Booking Web Application (`api.py`)
- FastAPI-based web application for simulating ride bookings
- Generates realistic ride data using Faker library
- Sends ride confirmations to Azure Event Hubs
- Simple web interface with booking confirmation

### 2. Data Generation (`data.py`)
- Comprehensive ride data model with 40+ fields
- Includes passenger, driver, vehicle, location, and pricing information
- Realistic mappings for vehicle types, payment methods, cities, etc.
- Uses Faker for generating synthetic but realistic data

### 3. Event Hub Integration (`connection.py`)
- Sends generated ride data to Azure Event Hubs
- Configurable batch processing
- Error handling and logging

### 4. Data Ingestion (`Code_Files/ingest.py`)
- Streams data from Azure Event Hubs into Databricks
- Uses Kafka protocol for Event Hubs integration
- Configurable streaming parameters

### 5. Bronze Layer Processing (`Code_Files/bronze_adls.ipynb`)
- Ingests raw JSON data from Azure Blob Storage
- Creates Delta tables for mapping data and bulk rides
- Foundation layer for data lakehouse architecture

### 6. Silver Layer Processing (`Code_Files/silver_obt.ipynb`, `silver.py`)
- Transforms raw ride data with proper schema
- Joins with mapping tables for enriched data
- Prepares data for dimensional modeling

### 7. Dimensional Modeling (`Code_Files/model.py`)
- Creates dimension tables: Passenger, Driver, Vehicle
- Implements Slowly Changing Dimensions (SCD Type 1)
- Streaming data warehouse implementation

## Data Model

### Fact Table: Fact
- Ride identifiers and timestamps
- Location data (pickup/dropoff)
- Pricing and payment information
- Ratings and feedback

### Dimension Tables
- **Passenger**: User information and contact details
- **Driver**: Driver profiles and ratings
- **Vehicle**: Vehicle specifications and types
- **Payment**: Payment information
- **Booking**: Booking information  
- **Location**: Located at

### Mapping Tables
- Cities, vehicle types, payment methods, ride statuses
- Cancellation reasons, vehicle makes

## Technologies Used

- **Web Framework**: FastAPI
- **Data Generation**: Faker
- **Streaming**: Azure Event Hubs
- **Data Processing**: Databricks, PySpark
- **Storage**: Delta Lake
- **Data Pipeline**: Databricks Pipelines
- **Templating**: Jinja2

## Setup Instructions

### Prerequisites
- Python 3.12+
- Azure subscription with Event Hubs
- Databricks workspace
- Azure Blob Storage account

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Uber_Data_Engineer_Project
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up environment variables:
Create a `.env` file with:
```
CONNECTION_STRING=your_event_hub_connection_string
EVENT_HUBNAME=your_event_hub_name
```

4. Run the web application:
```bash
python api.py
```

### Databricks Setup

1. Upload notebooks to Databricks workspace
2. Configure Event Hubs connection in Databricks secrets
3. Set up Delta tables and pipelines
4. Configure Azure Blob Storage mounts

## Usage

1. **Generate Data**: Access the web app at `http://localhost:8000` and book rides
2. **Monitor Streaming**: Check Event Hubs for incoming messages
3. **Process Data**: Run Databricks notebooks for bronze/silver processing
4. **Query Warehouse**: Access dimension and fact tables for analytics

## Data Flow

1. User books a ride through the web interface
2. Ride data is generated and sent to Azure Event Hubs
3. Databricks ingests streaming data into bronze layer
4. Data is transformed and enriched in silver layer
5. Dimension tables are updated with SCD logic
6. Data warehouse is ready for analytics and reporting

## Sample Data

The `Data/` folder contains sample JSON files with:
- Bulk ride data
- Mapping tables for cities, vehicle types, payment methods, etc.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is for educational purposes. Please check individual component licenses.




