# NYC Yellow Taxi Activity and Weekly Gasoline Prices

## Team Contributions

| Team member | Project work | Original responsibilities |
| --- | --- | --- |
| Seth Prisament | Built notebooks 01 and 02 to import the source data, aggregate taxi trips, and join weekly gas prices. Responsible for reporting the GitHub, Databricks, and GCS locations. | Imported, cleaned, and processed taxi and gasoline data, aggregated weekly taxi metrics, and joined the datasets to create an analysis-ready RDD. |
| Gursimrat Grewal | Built notebook 03 and produced the exploratory analysis and visualizations. Responsible for reporting those results. | Obtain and inspect gasoline price data, upload it to Google Cloud Storage, and collaborate on preprocessing and joins. |
| Brian Rice | Responsible for efficiency testing and reporting the efficiency improvements and cluster specifications. | Coordinate the project, organize meetings, assist/fix git issues and compare analysis approaches and cloud costs. |
| Esteban Castro | Updated the README and checked the notebooks against the team checklist. Responsible for installing the packages listed in `requirements.txt` through the Databricks cluster’s Libraries tab. | Define research questions and identify Spark operations for the analysis. |

## Problem Statement

This project uses Apache Spark to join NYC Yellow Taxi Trip Records with weekly NYC gasoline prices. It examines how gasoline prices are associated with weekly trip counts, average trip distance, average fares and total charges, fare per mile, and estimated fuel cost per trip.

Our research questions are:

1. How are weekly gasoline prices associated with the number of taxi trips?
2. Are higher gasoline prices associated with shorter average trip distances?
3. Are higher gasoline prices associated with higher trip costs or costs per mile?
4. How do estimated fuel costs vary across gasoline price periods?

The analysis measures associations. It estimates fuel cost per trip from weekly average trip distance and gasoline price, assuming 30 miles per gallon. The trip records contain no fuel consumption measurements.

## Data Sources with URLs

| Dataset | Provider | URL | Rows | File size |
| --- | --- | --- | ---: | ---: |
| Yellow Taxi Trip Records | New York City Taxi and Limousine Commission (TLC) | [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | 46,494,548 | ~798.93 MB across 12 files |
| Gasoline Retail Prices Weekly Average by Region: Beginning January 2017 | New York State Energy Research and Development Authority (NYSERDA), via NY Open Data | [Weekly Regional Gasoline Prices](https://data.ny.gov/Energy-Environment/Gasoline-Retail-Prices-Weekly-Average-by-Region-Be/nqur-w4p7) | 510 | ~68 KB |

Taxi totals use the 12 files listed below. Gasoline figures are for the downloaded project CSV snapshot.

For taxi data, expand the relevant year under **Trip Record Data Download Links** and select **Yellow Taxi Trip Records** for each required month. For gasoline prices, export the NY Open Data dataset and retain the dates covering the taxi analysis period, including the Monday that starts the first included week.

## Data Description

### NYC Yellow Taxi Data Overview

The dataset consists of 12 monthly Parquet files covering October 2025 through September 2026, containing approximately 46.5 million taxi trip records.

| File Name | Rows | Size (MB) | File Name | Rows | Size (MB) |
| --- | ---: | ---: | --- | ---: | ---: |
| `yellow_tripdata_2025-10.parquet` | 4,428,699 | 75.27 | `yellow_tripdata_2026-04.parquet` | 3,831,240 | 64.82 |
| `yellow_tripdata_2025-11.parquet` | 4,181,444 | 71.13 | `yellow_tripdata_2026-05.parquet` | 4,090,836 | 69.70 |
| `yellow_tripdata_2025-12.parquet` | 4,305,006 | 73.70 | `yellow_tripdata_2026-06.parquet` | 3,837,248 | 65.47 |
| `yellow_tripdata_2026-01.parquet` | 3,724,889 | 64.17 | `yellow_tripdata_2026-07.parquet` | 3,530,109 | 61.69 |
| `yellow_tripdata_2026-02.parquet` | 3,399,866 | 58.68 | `yellow_tripdata_2026-08.parquet` | 3,336,716 | 59.04 |
| `yellow_tripdata_2026-03.parquet` | 3,952,451 | 67.89 | `yellow_tripdata_2026-09.parquet` | 3,876,044 | 67.37 |

### Weekly Gasoline Prices

The source reports weekly regional prices in dollars per gallon. The pipeline uses the Monday date and NYC average price.

## Data Types

### Taxi Inputs

The project data description reports these Spark types for the source Parquet files. Notebook 02 reads the column names from the Parquet files and converts the selected metric values to Python floats before aggregation.

| Reported Spark type | Source columns |
| --- | --- |
| `timestamp_ntz` | `tpep_pickup_datetime`, `tpep_dropoff_datetime` |
| `int` | `VendorID`, `PULocationID`, `DOLocationID` |
| `bigint` (long) | `passenger_count`, `RatecodeID`, `payment_type` |
| `double` | `trip_distance`, `fare_amount`, `extra`, `mta_tax`, `tip_amount`, `tolls_amount`, `improvement_surcharge`, `total_amount`, `congestion_surcharge`, `Airport_fee`, `cbd_congestion_fee` |
| `string` | `store_and_fwd_flag` |

### Gasoline Inputs

| CSV column | As read in notebook 01 | After parsing in notebook 02 |
| --- | --- | --- |
| `Date` | String in `MM/DD/YYYY` format | Python `datetime.date` |
| `New York City Average ($/gal)` | String | Python `float` |

### Weekly Analysis Columns

Notebook 02 builds the joined RDD and saves it as text. Notebook 03 parses the rows and loads them into pandas.

| Column | Joined RDD type | Notebook 03 pandas type |
| --- | --- | --- |
| `week_start` | `datetime.date` | Datetime |
| `trip_count` | `int` | `float64` because the parser casts all numeric fields to floats |
| `avg_passenger_count`, `avg_trip_distance`, `avg_fare_amount`, `avg_tip_amount`, `avg_total_amount`, `nyc_gas_price` | `float` when present | `float64` |
| `cost_per_mile`, `est_fuel_cost_per_trip`, `fuel_pct_of_fare` | Computed in notebook 03 | `float64` |
| `gas_level` | Computed in notebook 03 | Ordered categorical (Low, Medium, High) |

## Repository Structure

```
gas_price_and_taxi_trips/
├── README.md
├── 01_import_gas_taxi.ipynb
├── 02_process_gas_taxi.ipynb
├── 03_analysis.ipynb
└── requirements.txt
```

## Run Order

Run the notebooks in Databricks on compute that supports Spark RDDs. The notebooks use the `gcp_scope_gas_price_taxi_trips` Databricks secret scope to access the project bucket in Google Cloud Storage (GCS). Before notebook 03, install the packages listed in [requirements.txt](requirements.txt) through the cluster’s **Libraries → Install new → Workspace** by selecting the file. [Databricks installation instructions](https://docs.databricks.com/gcp/en/libraries/workspace-files-libraries)

1. [01_import_gas_taxi.ipynb](01_import_gas_taxi.ipynb) is reading 12 monthly Yellow Taxi Parquet files (Oct. 2025 through Sep. 2026) and we are using the weekly regional gasoline price CSV from GCS. We are converting the inputs to Spark RDDs and writing them as text under `gs://taxi-data-group-project/rdds/taxi` and `gs://taxi-data-group-project/rdds/gas`.
2. [02_process_gas_taxi.ipynb](02_process_gas_taxi.ipynb) is reading the saved RDDs and useing the source taxi Parquet files to recover the column names. Its filtering the inputs to the study period, groups taxi trips by the Monday of pickup, and computes weekly trip counts and averages for passenger count, trip distance, fare, tip, and total charge. It is joining these metrics with NYC gasoline prices on the Monday date and writes `analysis_rdd` and `analysis_rdd_header` under the same GCS `rdds` path.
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

## Checklist Status

| Item | Verified status |
| --- | --- |
| Import, process, and analyze | Notebooks 01–03 contain the import, weekly join, and visualizations for all four research questions above. |
| Weekly row count | The saved analysis shows 53 joined weeks and 51 full weeks after filtering. The checklist target is 52. |
| Average trip duration | Notebook 02 does not calculate it. |
| Efficiency testing | Notebook 02 filters before weekly aggregation and uses `groupByKey()`. The notebooks contain no recorded `reduceByKey()` comparison, cache or persistence test, or benchmark explanation. |
| Cluster setup | The notebook configuration sections are placeholders. Installation of the required packages on the cluster and the cluster specifications are unverified. |
