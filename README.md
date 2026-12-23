# 4SF25CI030_3A_FINAL_PROJECT
Final Project / Mini Project using  PySpark 
# Divvy Bike-Share Data Analysis Using PySpark


## Dataset Details

- **Dataset Name:** Chicago Divvy Bike-Share Trips (2025)
- **Source:** [Kaggle Dataset]
              (https://www.kaggle.com/datasets/abdurrahmanhakanacar/chicago-divvy-bikeshare-trips-2021-2025)
- **File Name:** divvy_clean_2025.csv
- **File Size:** Approximately 788.67 MB
- **Total Rows:** 5,400,008
- **Total Columns:** 10

The dataset contains details about bike rides, such as ride type, starting and ending time, station names, membership type and trip duration.


## Transformations Performed

Some of the transformations  performed include:

- Extracting the trip date and month.
- Grouping trips based on their duration.
- Categorising trips based on starting time.
- Converting trip duration from minutes to hours.
- Identifying weekdays and weekends.
- Creating routes using starting and ending stations.
- Extracting the ending hour of each trip.
- Identifying long-duration trips.
- Classifying trips into peak and non-peak hours.

## Project File

- `FinalProject_PySpark.ipynb` – Contains the code, data processing steps and analysis performed throughout the project.

**Note:** I was unable to upload the generated Parquet files to this GitHub repository due to a local environment issue while saving the data in Parquet format.


## What I Learned

Through this project, I got practical experience working with a large dataset using PySpark. I learned how to load data, understand schemas, identify data quality issues, perform transformations,

This project also helped me understand how Apache Spark can be used to process large amounts of data.
