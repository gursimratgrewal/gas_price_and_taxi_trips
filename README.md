# NYC Yellow Taxi Activity and Weekly Gasoline Prices

## Team Members

| Team member | Responsibilities |
| --- | --- |
| Esteban Castro | Define research questions and identify Spark operations for the analysis. |
| Brian Rice | Coordinate the project, organize meetings, assist/fix git issues and compare analysis approaches and cloud costs. |
| Seth Prisament | Imported, cleaned, and processed taxi and gasoline data, aggregated weekly taxi metrics, and joined the datasets to create an analysis-ready RDD. |
| Gursimrat Grewal | Obtain and inspect gasoline price data, upload it to Google Cloud Storage, and collaborate on preprocessing and joins. |

## Problem Statement

This project will examine how weekly gasoline prices are associated with yellow taxi activity and trip costs in New York City. We plan to use Apache Spark to combine NYC Yellow Taxi Trip Records with weekly NYC gasoline prices and analyze how changes in gas price are associated with trip volume, distance, duration, fares, and cost per mile.

Our research questions are:

1. How are weekly gasoline prices associated with the number of taxi trips?
2. Are higher gasoline prices associated with shorter average trip distances?
3. Are higher gasoline prices associated with higher trip costs or costs per mile?
4. Does the relationship between trip volume and gasoline prices vary by pickup location?
5. How do estimated fuel costs vary across gasoline price periods?

The analysis will describe associations. Establishing that gasoline prices cause changes in taxi activity would require additional evidence and controls. Fuel costs will be estimates based on an explicitly stated fuel-efficiency assumption, because the supplied trip schema does not contain fuel consumption.

## Data Sources with URLs

| Dataset | Provider | URL |
| --- | --- | --- |
| Yellow Taxi Trip Records | New York City Taxi and Limousine Commission (TLC) | [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| Gasoline Retail Prices Weekly Average by Region: Beginning January 2017 | New York State Energy Research and Development Authority (NYSERDA), via NY Open Data | [Weekly Regional Gasoline Prices](https://data.ny.gov/Energy-Environment/Gasoline-Retail-Prices-Weekly-Average-by-Region-Be/nqur-w4p7) |

For taxi data, expand the relevant year under **Trip Record Data Download Links** and select **Yellow Taxi Trip Records** for each required month. For gasoline prices, export the NY Open Data dataset and retain the dates covering the taxi analysis period, including the Monday that starts the first included week.

## Data Description

### NYC Yellow Taxi Data Overview

The dataset consists of 12 monthly Parquet files covering October 2025 through September 2026, containing approximately 46.5 million taxi trip records.

| File Name | Records | File Size (MB) |
|---|---:|---:|
| `yellow_tripdata_2025-10.parquet` | 4,428,699 | 75.27 |
| `yellow_tripdata_2025-11.parquet` | 4,181,444 | 71.13 |
| `yellow_tripdata_2025-12.parquet` | 4,305,006 | 73.70 |
| `yellow_tripdata_2026-01.parquet` | 3,724,889 | 64.17 |
| `yellow_tripdata_2026-02.parquet` | 3,399,866 | 58.68 |
| `yellow_tripdata_2026-03.parquet` | 3,952,451 | 67.89 |
| `yellow_tripdata_2026-04.parquet` | 3,831,240 | 64.82 |
| `yellow_tripdata_2026-05.parquet` | 4,090,836 | 69.70 |
| `yellow_tripdata_2026-06.parquet` | 3,837,248 | 65.47 |
| `yellow_tripdata_2026-07.parquet` | 3,530,109 | 61.69 |
| `yellow_tripdata_2026-08.parquet` | 3,336,716 | 59.04 |
| `yellow_tripdata_2026-09.parquet` | 3,876,044 | 67.37 |


### Weekly Gasoline Prices

Each row contains a weekly date and average gasoline prices for regions across New York State. This project will use **`Date`** and **`New York City Average ($/gal)`**. The source identifies dates by the Monday of each week and reports prices in dollars per gallon. See the [NY Open Data dataset](https://data.ny.gov/Energy-Environment/Gasoline-Retail-Prices-Weekly-Average-by-Region-Be/nqur-w4p7).

The HW1 contract reports:

- **Records in the downloaded snapshot:** 510
- **Reported file size:** approximately 68 KB

The analysis will filter the gasoline data to the weeks needed for the selected taxi months.

## Schema

### Taxi Input Schema

| Column | Reported data type |
| --- | --- |
| `VendorID` | integer |
| `tpep_pickup_datetime` | timestamp_ntz |
| `tpep_dropoff_datetime` | timestamp_ntz |
| `passenger_count` | long |
| `trip_distance` | double |
| `RatecodeID` | long |
| `store_and_fwd_flag` | string |
| `PULocationID` | integer |
| `DOLocationID` | integer |
| `payment_type` | long |
| `fare_amount` | double |
| `extra` | double |
| `mta_tax` | double |
| `tip_amount` | double |
| `tolls_amount` | double |
| `improvement_surcharge` | double |
| `total_amount` | double |
| `congestion_surcharge` | double |
| `Airport_fee` | double |
| `cbd_congestion_fee` | double |

### Gasoline Input Schema

During Spark ingestion, `Date` will be parsed and cast to a date for joining, and price columns will be cast to numeric types.

| Column Name                    | Data Type         |
|--------------------------------|-------------------|
| Date                           | Date (MM/DD/YYYY) |
| New York State Average ($/gal) | double  |
| Albany Average ($/gal)         | double  |
| Batavia Average ($/gal)        | double  |
| Binghamton Average ($/gal)     | double  |
| Buffalo Average ($/gal)        | double  |
| Dutchess Average ($/gal)       | double  |
| Elmira Average ($/gal)         | double  |
| Glens Falls Average ($/gal)    | double  |
| Ithaca Average ($/gal)         | double  |
| Kingston Average ($/gal)       | double  |
| Nassau Average ($/gal)         | double  |
| New York City Average ($/gal)  | double  |
| Rochester Average ($/gal)      | double  |
| Syracuse Average ($/gal)       | double  |
| Utica Average ($/gal)          | double  |
| Watertown Average ($/gal)      | double  |
| White Plains Average ($/gal)   | double  |

## Repository Structure

```
gas_price_and_taxi_trips/
├── README.md
├── 01_import_gas_taxi.ipynb
├── 02_process_gas_taxi.ipynb
├── 03_analysis.ipynb
└── requirements.txt

1. `01_import_gas_taxi.ipynb`: Loads the NYC Yellow Taxi trip records for October 2025 through September 2026 and the weekly NY gasoline price CSV from GCS, converts the datasets into RDDs, and saves them to GCS.

2. `02_process_gas_taxi.ipynb`: Imports the taxi and gasoline RDDs, cleans and filters the data, aggregates taxi trips by week, and calculates weekly trip counts and average trip metrics. Joins the taxi and gasoline RDDs by week and saves the final analysis-ready RDD and column headers to GCS.

3. `03_analysis.ipynb`: 

```
