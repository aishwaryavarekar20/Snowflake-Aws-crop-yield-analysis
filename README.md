# Snowflake-Aws-crop-yield-analysis

## Project Title

Agriculture Climate and Crop Yield Analysis

## Description

Agriculture Climate and Crop Yield Analysis is an interactive Power BI dashboard that explores how temperature, humidity, and rainfall relate to crop yield. It breaks results down by location, crop, season, and year, so you can see which conditions are associated with higher or lower yields for each crop and region.

## Motivation

Farming decisions depend on weather, but climate records and yield records are usually kept separately and are hard to compare. This project brings them together in one place, so users can explore patterns in seasonal weather and crop performance without writing queries or building charts from scratch.

## Overview

The report has four pages, each focused on one climate factor or on yield:

| Page | What it shows |
|---|---|
| **Temperature Analysis** | Average temperature by year, crop, location, and season |
| **Humidity Analysis** | Average humidity by year, crop, location, and season |
| **Rainfall Analysis** | Average rainfall by year, crop, location, and season |
| **Yield Analysis** | Average yield by year, crop, location, and season |

## Data Model

The report uses one table, **AGRICULTURE**, which holds one row per record.

| Field | What it holds |
|---|---|
| Year | Year of the record |
| Season | Season of the record |
| Location | Growing location |
| Crops | Crop type |
| Temperature | Temperature reading |
| Humidity | Humidity reading |
| Rainfall | Rainfall reading |
| Yield | Crop yield |

Rainfall Page
<img width="1293" height="722" alt="Rainfall Page" src="https://github.com/user-attachments/assets/37917ca6-e0f1-41c1-a643-abd554e73c78" />

Temperature Page
<img width="1298" height="727" alt="Temperature Page" src="https://github.com/user-attachments/assets/5c6e2bae-2216-418f-ac87-835fc5124792" />

Humidity Page
<img width="1282" height="720" alt="Humidity Page" src="https://github.com/user-attachments/assets/ba184f49-9e72-405b-bfb6-f22317ff77ae" />

Yield Page 
<img width="1297" height="722" alt="Yield Page" src="https://github.com/user-attachments/assets/0ef317d8-36db-4721-be46-378bb5501d56" />

## Key Metrics

| Metric | Meaning |
|---|---|
| Average Temperature | Mean temperature for a year, crop, location, or season |
| Average Humidity | Mean humidity for a year, crop, location, or season |
| Average Rainfall | Mean rainfall for a year, crop, location, or season |
| Average Yield | Mean crop yield for a year, crop, location, or season |

## Features

- **Climate comparison**: compare temperature, humidity, and rainfall across seasons and locations.
- **Crop comparison**: see how each crop's yield and climate conditions differ.
- **Year-over-year trends**: track how averages change from year to year.
- **Seasonal breakdown**: see which seasons have the highest rainfall, humidity, or yield.

## Tools

| Tool | Used for |
|---|---|
| AWS | Cloud infrastructure for storing and moving the data |
| Snowflake | Storing and querying the agriculture data |
| Power BI Desktop | Building the report, data model, and visuals |
