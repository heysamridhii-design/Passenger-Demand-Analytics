# TRANSITIQ -- Passenger Demand Analytics

**A Big Data Engineering and Passenger Demand Intelligence Platform**

TRANSITIQ is an academic/industrial-style Big Data Analytics project
designed to analyze historical passenger booking data, identify
travel-demand patterns, explore route-level trends, and estimate future
passenger demand.

The project brings together distributed data processing, analytics,
machine learning, and interactive visualization using **Hadoop
MapReduce, Apache Spark, Spark SQL, Spark MLlib, Python, and
Streamlit**.

> **Project status:** This README describes the intended project
> architecture and modules. Only features and technologies that are
> actually implemented and configured in the repository should be
> presented as completed. Cassandra is optional/planned unless it has
> been integrated.

------------------------------------------------------------------------

## Table of Contents

-   [Project Overview](#project-overview)
-   [Problem Statement](#problem-statement)
-   [Objectives](#objectives)
-   [Key Features](#key-features)
-   [Technology Stack](#technology-stack)
-   [System Architecture](#system-architecture)
-   [Project Workflow](#project-workflow)
-   [Project Modules](#project-modules)
-   [Repository Structure](#repository-structure)
-   [Dataset](#dataset)
-   [Installation and Setup](#installation-and-setup)
-   [Running the Project](#running-the-project)
-   [Dashboard Sections](#dashboard-sections)
-   [Machine Learning and Evaluation](#machine-learning-and-evaluation)
-   [Expected Outcomes](#expected-outcomes)
-   [Future Enhancements](#future-enhancements)
-   [Limitations](#limitations)
-   [Contributing](#contributing)
-   [License](#license)
-   [Project Information](#project-information)

------------------------------------------------------------------------

## Project Overview

Transportation systems generate large volumes of passenger and booking
data. Analyzing this data can help reveal when demand is highest, which
routes are frequently used, and how demand changes across days and
months.

TRANSITIQ processes historical passenger booking records and presents
the resulting information through analytical outputs and an interactive
dashboard.

The platform is intended to support:

-   Passenger-demand analysis
-   Monthly and daily demand trends
-   Peak travel-period identification
-   Route-level demand analysis
-   Weekday and weekend comparisons
-   Historical-data-based demand forecasting
-   Interactive charts and geographical visualizations

## Problem Statement

Passenger-demand information can be difficult to analyze when records
are large, distributed, or spread across multiple datasets. Without a
structured analytics workflow, it can be challenging to identify
recurring travel patterns and communicate findings clearly.

TRANSITIQ addresses this problem through a workflow that combines data
preparation, distributed processing, analytical modelling, and
dashboard-based visualization.

## Objectives

1.  Process passenger-booking datasets using Big Data technologies.
2.  Clean and prepare raw data for reliable analysis.
3.  Analyze passenger demand across different time periods.
4.  Identify high-demand routes and peak travel periods.
5.  Use Hadoop and Apache Spark for distributed data processing.
6.  Apply machine-learning techniques to estimate passenger demand.
7.  Present analytical results through an interactive dashboard.
8.  Communicate findings that may support transportation planning.

## Key Features

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  Demand Overview                     Displays overall passenger-demand
                                      and booking statistics.

  Monthly Demand Analysis             Shows how demand varies across
                                      months.

  Route Analytics                     Compares demand across available
                                      routes.

  Time-Based Analytics                Explores daily, weekday, and
                                      weekend patterns.

  Geographical Visualization          Displays selected intercity routes
                                      on a map.

  Demand Forecasting                  Compares actual demand with model
                                      predictions.

  Transport Mode Lab                  Provides an interactive,
                                      scenario-based comparison of
                                      transport options.

  Interactive Dashboard               Presents KPIs, charts, tables, and
                                      visual insights in one interface.
  -----------------------------------------------------------------------

**Note:** The Transport Mode Lab is a scenario-based comparison. Its
assumptions should not be interpreted as measured, mode-wise passenger
demand unless supported by the dataset.

## Technology Stack

  -----------------------------------------------------------------------
  Technology                          Role in the Project
  ----------------------------------- -----------------------------------
  Python                              Main programming and data-analysis
                                      language

  Hadoop HDFS                         Distributed storage for large
                                      datasets

  Hadoop MapReduce                    Distributed batch processing

  Apache Spark                        Distributed data processing and
                                      analytics

  Spark SQL                           Data querying, aggregation, and
                                      analysis

  Spark MLlib                         Machine-learning workflows

  Pandas                              Data manipulation and preprocessing

  NumPy                               Numerical operations

  Scikit-learn                        Supporting machine-learning
                                      utilities and evaluation, if used

  Plotly                              Interactive charts and
                                      visualizations

  Streamlit                           Interactive web dashboard

  Folium                              Geographical map visualization

  streamlit-folium                    Embedding Folium maps in Streamlit

  Cassandra                           Optional/planned NoSQL integration;
                                      include as an active dependency
                                      only if implemented
  -----------------------------------------------------------------------

## System Architecture

The intended high-level processing flow is:

``` text
          Raw Passenger Booking Data
                     |
                     v
             Data Preprocessing
       (cleaning, validation, formatting)
                     |
                     v
             Distributed Storage
                  HDFS
                     |
                     v
          Hadoop MapReduce Processing
                     |
                     v
             Apache Spark Layer
          (Spark Core + Spark SQL)
                     |
          +----------+-----------+
          |                      |
          v                      v
   Demand Analytics        Prepared Features
                                 |
                                 v
                         Spark MLlib Model
                                 |
                                 v
                         Demand Predictions
          |                      |
          +----------+-----------+
                     |
                     v
             Processed Outputs
                     |
                     v
             Streamlit Dashboard
                     |
                     v
       Charts • KPIs • Maps • Insights
```

This diagram represents the intended architecture. Adjust it to match
the actual execution order and integrations in your implementation.

## Project Workflow

1.  **Data Collection** -- Load the available passenger-booking
    datasets.
2.  **Data Preprocessing** -- Clean records, handle missing values,
    remove duplicates where appropriate, and convert data types.
3.  **Data Storage** -- Organize raw and processed datasets; use HDFS
    when the Hadoop layer is configured.
4.  **MapReduce Processing** -- Run distributed batch aggregation using
    the MapReduce implementation.
5.  **Spark Processing** -- Process data with Apache Spark and Spark
    SQL.
6.  **Exploratory Analysis** -- Examine route, monthly, daily, and
    weekday/weekend patterns.
7.  **Model Development** -- Prepare features and train the selected
    forecasting model.
8.  **Model Evaluation** -- Evaluate predictions using suitable
    regression metrics.
9.  **Dashboard Development** -- Display analytical outputs using
    Streamlit.
10. **Visualization and Insights** -- Present the findings through
    charts, tables, and maps.

## Project Modules

### 1. Data Collection

Loads the historical passenger-booking datasets available to the
project.

### 2. Data Preprocessing

Prepares raw records for analysis. Typical operations include:

-   Handling missing or invalid values
-   Removing duplicate records where appropriate
-   Converting columns to suitable data types
-   Standardizing date and route fields
-   Validating the processed dataset

### 3. Hadoop MapReduce Processing

Uses distributed MapReduce operations to process passenger-booking
records and generate aggregated demand results.

### 4. Apache Spark Analytics

Uses Spark processing and Spark SQL for scalable transformations,
aggregations, route analysis, and time-based analysis.

### 5. Demand Pattern Analysis

Explores:

-   Monthly demand trends
-   Daily demand patterns
-   Weekday and weekend differences
-   Peak travel periods
-   Route-level demand variation

### 6. Demand Forecasting

Uses a Random Forest regression prototype to estimate passenger demand
from historical patterns. Model performance should be reported using the
evaluation results produced by the actual training run.

### 7. TRANSITIQ Dashboard

Provides an interactive interface for viewing KPIs, analytical charts,
selected route maps, comparisons, and forecasting outputs.

## Repository Structure

The following is a **recommended** structure. Keep your existing working
paths if they differ, and include only files that exist in your
repository.

``` text
Passenger-Demand-Analytics/
│
├── data/
│   ├── raw/
│   │   ├── dataset_A.csv
│   │   ├── dataset_B.csv
│   │   ├── dataset_C.csv
│   │   ├── dataset_D.csv
│   │   └── dataset_E.csv
│   │
│   ├── processed/
│   │   ├── cleaned_data.csv
│   │   └── aggregated_data.csv
│   │
│   └── README.md
│
├── scripts/
│   ├── clean_india_data.py
│   ├── data_preprocessing.py
│   └── data_validation.py
│
├── mapreduce/
│   ├── src/
│   │   └── PassengerDemand.java
│   └── README.md
│
├── spark/
│   ├── spark_processing.py
│   ├── spark_sql_analysis.py
│   ├── route_analysis.py
│   └── daily_demand_analysis.py
│
├── ml/
│   ├── train_model.py
│   ├── evaluate_model.py
│   └── predictions.py
│
├── dashboard/
│   ├── app.py
│   ├── theme.py
│   └── data/
│       ├── monthly_demand.csv
│       ├── top_routes.csv
│       ├── weekday_demand.csv
│       ├── daily_demand.csv
│       ├── predictions.csv
│       └── india_monthly_demand.csv
│
├── outputs/
│   ├── mapreduce/
│   ├── spark/
│   ├── predictions/
│   └── reports/
│
├── notebooks/
│   └── exploratory_analysis.ipynb
│
├── docs/
│   ├── architecture/
│   ├── screenshots/
│   └── project_report/
│
├── requirements.txt
├── .gitignore
├── README.md
└── LICENSE
```

## Dataset

TRANSITIQ uses historical passenger-booking data provided in CSV format.

Place original datasets inside `data/raw/` and cleaned or aggregated
datasets inside `data/processed/`, if your project follows this
directory layout.

Before publishing the repository:

-   Document the source of each dataset.
-   Mention the dataset's licence or usage restrictions.
-   Do not commit private, confidential, or restricted data.
-   If the datasets are too large for GitHub, provide an approved
    download/source link and explain where the files should be placed.
-   Document the important columns, their meanings, and the target
    variable used for forecasting.

**Dataset source and schema:** Add the actual dataset source, record
count, date range, and column descriptions here. These details must come
from your dataset; they should not be guessed.

## Installation and Setup

### Prerequisites

-   Windows with WSL2 and Ubuntu, or a compatible Linux environment
-   Python 3
-   Java Development Kit (JDK)
-   Hadoop, if running the HDFS/MapReduce components
-   Apache Spark, if running the Spark components
-   Git
-   VS Code (recommended)

> Hadoop and Spark require environment-specific configuration.
> Installing the Python packages alone does not configure HDFS, Java,
> Hadoop, or Spark.

### 1. Clone the Repository

``` bash
git clone <YOUR_REPOSITORY_URL>
cd Passenger-Demand-Analytics
```

Replace `<YOUR_REPOSITORY_URL>` with your actual Git repository URL.

### 2. Create and Activate a Virtual Environment

On Linux or WSL Ubuntu:

``` bash
python3 -m venv spark-env
source spark-env/bin/activate
```

On Windows PowerShell:

``` powershell
python -m venv spark-env
.\spark-env\Scripts\Activate.ps1
```

If you already have a virtual environment, activate that environment
instead of creating another one.

### 3. Install Python Dependencies

``` bash
pip install -r requirements.txt
```

### 4. Configure Hadoop (if required)

Make sure Java and Hadoop are installed and their environment
variables/configuration are set for your system.

Start HDFS services in a configured Hadoop environment:

``` bash
start-dfs.sh
```

Check Java/Hadoop processes:

``` bash
jps
```

The exact services shown depend on your Hadoop configuration.

### 5. Run the Dashboard

If the dashboard entry point is `dashboard/app.py`, run:

``` bash
streamlit run dashboard/app.py
```

Open the local address printed by Streamlit. The default is:

``` text
http://localhost:8501
```

If your current project uses a different dashboard path, use that actual
path.

## Running the Project

A typical run sequence is:

1.  Put the source datasets in the expected raw-data directory.
2.  Run the preprocessing script.
3.  Run the Hadoop MapReduce job if the Hadoop module is implemented and
    configured.
4.  Run the Spark processing and analysis scripts.
5.  Train and evaluate the forecasting model.
6.  Ensure the dashboard's required processed CSV files are available.
7.  Start the Streamlit dashboard.

Example commands below are **templates**. Replace filenames with the
actual scripts in your repository:

``` bash
python scripts/data_preprocessing.py
python spark/spark_processing.py
python ml/train_model.py
streamlit run dashboard/app.py
```

Run only the commands for modules that are present and configured in
your project.

## Dashboard Sections

The TRANSITIQ dashboard is designed around the following sections:

1.  **Overview** -- High-level demand indicators and summary statistics.
2.  **India Geographical Map** -- Geographical view of selected routes
    or locations.
3.  **Route Analytics** -- Route-level demand comparisons.
4.  **Time Analytics** -- Daily, monthly, and weekday/weekend trends.
5.  **Demand Forecasting** -- Actual-versus-predicted demand
    visualization.
6.  **Transport Mode Lab** -- Interactive scenario-based comparison of
    transport options.

### Dashboard Screenshots

Add screenshots to `docs/screenshots/` and update the image paths below
to match the actual filenames.

``` markdown
![TRANSITIQ Dashboard Overview](docs/screenshots/dashboard-overview.png)
![TRANSITIQ Route Analytics](docs/screenshots/route-analytics.png)
![TRANSITIQ Demand Forecasting](docs/screenshots/demand-forecasting.png)
```

Suggested screenshots:

-   Dashboard Overview
-   India Geographical Map
-   Route Analytics
-   Time Analytics
-   Demand Forecasting
-   Transport Mode Lab

## Machine Learning and Evaluation

The forecasting prototype uses a **Random Forest regression model** to
estimate passenger demand based on historical data.

The following metrics can be used to evaluate regression performance:

  -----------------------------------------------------------------------
  Metric                              Purpose
  ----------------------------------- -----------------------------------
  R² Score                            Indicates how well the model
                                      explains variation in the target
                                      values.

  RMSE                                Measures prediction error while
                                      giving larger errors more weight.

  MAE                                 Measures the average absolute
                                      difference between actual and
                                      predicted values.
  -----------------------------------------------------------------------

Report the actual metric values from your model evaluation output. Do
not add assumed scores to the README.

The current model should be treated as an analytical prototype until it
has been validated on suitable unseen data and tested for production
requirements.

## Expected Outcomes

-   Better understanding of historical passenger-demand patterns
-   Identification of peak travel periods
-   Identification of high-demand routes in the available data
-   Distributed processing of booking records where Hadoop/Spark are
    configured
-   Forecast-based estimates of future demand
-   Interactive visualization of transportation analytics

## Future Enhancements

-   Real-time passenger-demand monitoring
-   Advanced time-series forecasting models
-   Route recommendation and optimization
-   Integration with live transportation APIs
-   Automated demand anomaly detection
-   More detailed geographical analytics
-   Production-ready deployment and scalability improvements
-   Optional NoSQL integration, such as Cassandra, if required by the
    project

## Limitations

-   Forecast quality depends on dataset size, completeness, feature
    quality, and validation methodology.
-   Historical patterns may not represent sudden changes or unusual
    travel events.
-   Geographical outputs depend on the accuracy and availability of
    route/location information.
-   The Transport Mode Lab is illustrative unless supported by measured
    mode-specific data.
-   Hadoop, Spark, and optional database integrations require separate
    environment setup.
-   Dashboard outputs depend on the availability and freshness of their
    input files.

## Contributing

Contributions and suggestions are welcome.

1.  Fork the repository.
2.  Create a feature branch.
3.  Make your changes.
4.  Test the changes locally.
5.  Submit a pull request describing the update.

For major changes, open an issue first to discuss the proposed
modification.

## License

Add the licence selected for this project before publishing. If you
choose the MIT License, include the full MIT licence text in a
root-level `LICENSE` file. Do not claim a licence until that file is
present.

## Project Information

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  Project Name                        TRANSITIQ -- Passenger Demand
                                      Analytics

  Domain                              Big Data Analytics and Data
                                      Engineering

  Project Type                        Academic / Industrial-style Big
                                      Data Project

  Primary Technologies                Hadoop, Apache Spark, Spark SQL,
                                      Spark MLlib, Python, Streamlit

  Main Objective                      Passenger-demand analysis and
                                      forecasting
  -----------------------------------------------------------------------

## Author

**Developed as a Big Data Engineering project** focused on
passenger-demand analytics, distributed data processing, machine
learning, and interactive visualization.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}TRANSITIQ`</strong>`{=html}`<br>`{=html} Turning
passenger data into meaningful travel-demand insights.
```{=html}
</p>
```
<img width="1885" height="1095" alt="Screenshot 2026-11-30 222229" src="https://github.com/user-attachments/assets/5be7e743-6d18-490c-a3f6-9cac1a78504b" />
<img width="1905" height="995" alt="Screenshot 2026-11-29 201902" src="https://github.com/user-attachments/assets/dc980757-80f4-40f4-988f-5077082cd55c" />
<img width="1896" height="1092" alt="Screenshot 2026-11-29 200922" src="https://github.com/user-attachments/assets/9efef2fc-a6d5-4a7e-9a1c-4e6c19abc911" />

