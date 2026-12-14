# NYC Yellow Taxi Activity and Weekly Gasoline Prices

## Team Members

| Team member | Project work | Original responsibilities |
| --- | --- | --- |
| Seth Prisament | Built notebooks 01 and 02 to import the source data, aggregate taxi trips, and join weekly gas prices. Responsible for reporting the GitHub, Databricks, and GCS locations. | Imported, cleaned, and processed taxi and gasoline data, aggregated weekly taxi metrics, and joined the datasets to create an analysis-ready RDD. |
| Gursimrat Grewal | Built notebook 03 and produced the exploratory analysis and visualizations. Responsible for reporting those results. | Obtain and inspect gasoline price data, upload it to Google Cloud Storage, and collaborate on preprocessing and joins. |
| Brian Rice | Responsible for efficiency testing and reporting the efficiency improvements and cluster specifications. | Coordinate the project, organize meetings, assist/fix git issues and compare analysis approaches and cloud costs. |
| Esteban Castro | Updated the README and checked the notebooks against the team checklist. Responsible for installing the packages listed in `requirements.txt` through the Databricks cluster’s Libraries tab. | Define research questions and identify Spark operations for the analysis. |

## Problem Statement

This project examines how weekly gasoline prices are associated with yellow taxi activity and trip costs in New York City. We use Spark to combine NYC Yellow Taxi Trip Records with weekly NYC gasoline prices and analyze how changes in gas price are associated with trip volume, distance, duration, fares, and cost per mile.

Our research questions are:

1. How are weekly gasoline prices associated with the number of taxi trips?
2. Are higher gasoline prices associated with shorter average trip distances?
3. Are higher gasoline prices associated with higher trip costs or costs per mile?
4. How do estimated fuel costs vary across gasoline price periods?

The analysis describes associations. Establishing that gasoline prices cause changes in taxi activity requires additional evidence and controls. Fuel costs are estimates based on an explicitly stated fuel-efficiency assumption, because the supplied trip schema does not contain fuel consumption.

## Data Sources with URLs

| Dataset | Provider | URL | Rows | File size |
| --- | --- | --- | ---: | ---: |
| Yellow Taxi Trip Records | New York City Taxi and Limousine Commission (TLC) | [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 46,494,548 | ~798.93 MB across 12 files |
| Gasoline Retail Prices Weekly Average by Region: Beginning January 2017 | New York State Energy Research and Development Authority (NYSERDA), via NY Open Data | [Weekly Regional Gasoline Prices](https://data.ny.gov/Energy-Environment/Gasoline-Retail-Prices-Weekly-Average-by-Region-Be/nqur-w4p7) | 510 | ~68 KB |

For taxi data, expand the relevant year under **Trip Record Data Download Links** and select **Yellow Taxi Trip Records** for each required month. For gasoline prices, export the NY Open Data dataset and retain the dates covering the taxi analysis period, including the Monday that starts the first included week.

## Data Description

### NYC Yellow Taxi Data Overview

The dataset consists of 12 monthly Parquet files covering October 2025 through September 2026, containing approximately 46.5 million taxi trip records.

| File Name | Records | File Size (MB) |
| --- | ---: | ---: |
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

Each row contains a weekly date and average gasoline prices for regions across New York State. This project uses **`Date`** and **`New York City Average ($/gal)`**. The source identifies dates by the Monday of each week and reports prices in dollars per gallon. See the [NY Open Data dataset](https://data.ny.gov/Energy-Environment/Gasoline-Retail-Prices-Weekly-Average-by-Region-Be/nqur-w4p7).

- **Records in the downloaded snapshot:** 510
- **Reported file size:** approximately 68 KB

The analysis filters the gasoline data to the weeks needed for the selected taxi months.

## Schema

### Taxi Input Schema

| Column Name | Data type | Column Name | Data type |
| --- | --- | --- | --- |
| `VendorID` | integer | `fare_amount` | double |
| `tpep_pickup_datetime` | timestamp_ntz | `extra` | double |
| `tpep_dropoff_datetime` | timestamp_ntz | `mta_tax` | double |
| `passenger_count` | long | `tip_amount` | double |
| `trip_distance` | double | `tolls_amount` | double |
| `RatecodeID` | long | `improvement_surcharge` | double |
| `store_and_fwd_flag` | string | `total_amount` | double |
| `PULocationID` | integer | `congestion_surcharge` | double |
| `DOLocationID` | integer | `Airport_fee` | double |
| `payment_type` | long | `cbd_congestion_fee` | double |

### Gasoline Input Schema

During Spark ingestion, `Date` is parsed and cast to a date for joining, and price columns will be cast to numeric types.

| Column Name | Data type | Column Name | Data type |
| --- | --- | --- | --- |
| Date | Date (MM/DD/YYYY) | Ithaca Average ($/gal) | double |
| New York State Average ($/gal) | double | Kingston Average ($/gal) | double |
| Albany Average ($/gal) | double | Nassau Average ($/gal) | double |
| Batavia Average ($/gal) | double | New York City Average ($/gal) | double |
| Binghamton Average ($/gal) | double | Rochester Average ($/gal) | double |
| Buffalo Average ($/gal) | double | Syracuse Average ($/gal) | double |
| Dutchess Average ($/gal) | double | Utica Average ($/gal) | double |
| Elmira Average ($/gal) | double | Watertown Average ($/gal) | double |
| Glens Falls Average ($/gal) | double | White Plains Average ($/gal) | double |

## Repository Structure

```
gas_price_and_taxi_trips/
├── README.md
├── 01_import_gas_taxi.ipynb
├── 02_process_gas_taxi.ipynb
├── 03_analysis.ipynb
└── requirements.txt
```

1. `01_import_gas_taxi.ipynb`: Loads the NYC Yellow Taxi trip records for October 2025 through September 2026 and the weekly NY gasoline price CSV from GCS, converts the datasets into RDDs, and saves them to GCS.

2. `02_process_gas_taxi.ipynb`: Imports the taxi and gasoline RDDs, cleans and filters the data, aggregates taxi trips by week, and calculates weekly trip counts and average trip metrics. Joins the taxi and gasoline RDDs by week and saves the final analysis-ready RDD and column headers to GCS.

3. `03_analysis.ipynb`: The purpose of this notebook is to analyze the weekly analysis RDD created in 02_process_gas_taxi.ipynb and answer the following questions with visualizations

   - How are weekly gasoline prices associated with the number of taxi trips?
   - Are higher gasoline prices associated with shorter average trip distances?
   - Are higher gasoline prices associated with higher trip costs or costs per mile?
   - How do estimated fuel costs vary across gasoline price periods?

## Run Order

Run the notebooks in Databricks on compute that supports Spark RDDs. The notebooks use the `gcp_scope_gas_price_taxi_trips` Databricks secret scope to access the project bucket in Google Cloud Storage (GCS). Before notebook 03, install the packages listed in [requirements.txt](requirements.txt) through the cluster’s **Libraries → Install new → Workspace** by selecting the file. [Databricks installation instructions](https://docs.databricks.com/gcp/en/libraries/workspace-files-libraries)

1. [01_import_gas_taxi.ipynb](01_import_gas_taxi.ipynb): Loads the NYC Yellow Taxi trip records for October 2025 through September 2026 and the weekly NY gasoline price CSV from GCS, converts the datasets into RDDs, and saves them to GCS.

2. [02_process_gas_taxi.ipynb](02_process_gas_taxi.ipynb): Imports the taxi and gasoline RDDs, cleans and filters the data, aggregates taxi trips by week, and calculates weekly trip counts and average trip metrics. Joins the taxi and gasoline RDDs by week and saves the final analysis-ready RDD and column headers to GCS.

3. [03_analysis.ipynb](03_analysis.ipynb) loads the joined RDD and column headers, keeps full weeks with Monday start dates from October 6, 2025 through September 21, 2026, and converts the weekly data to pandas. It uses correlations and Plotly charts to examine gasoline prices alongside trip counts, average trip distance, fares, total charges, and fare per mile. It also compares estimated per-trip fuel costs and their share of the average fare across low-, medium-, and high-price weeks.

Notebooks 01 and 02 use Spark's `saveAsTextFile`, which requires new output paths. If the expected outputs already exist, start at the notebook that consumes them.

## Project Locations

- [GitHub repository](https://github.com/gursimratgrewal/gas_price_and_taxi_trips)
- [Databricks Git folder](https://8259555061677259.9.gcp.databricks.com/browse/folders/2395941732083182?o=8259555061677259)
- GCS raw taxi files at `gs://taxi-data-group-project/taxi/` and the gasoline CSV at the bucket root. Notebooks write their outputs under `gs://taxi-data-group-project/rdds/`.

## Analysis Results

| Measure | Saved result |
| --- | --- |
| Weekly trip count | Gas price correlation of −0.17 |
| Average trip distance | Gas price correlation of −0.77 |
| Average fare, total charge, and fare per mile | Gas price correlations of +0.39, +0.49, and +0.78, respectively |
| Estimated fuel cost per trip | $0.66 in low-price weeks and $0.73 in high-price weeks at 30 MPG |
