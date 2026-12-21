# 4SF25CI019_3A_Assessment

# US Road Accident Analysis Using Apache PySpark

Project Overview

This project focuses on processing and analyzing large-scale road accident data in the United States from 2016 to 2023 using **Apache PySpark** on Databricks.

The main objective is to understand the dataset, identify data quality issues, perform data cleaning and transformations, and extract useful insights from accident records.

Dataset Description

- Dataset Name: US Accidents (2016–2023)
- Source: [Hugging Face – US Accidents Dataset](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023)
- File Format: CSV
The dataset contains information about accident severity, location, weather conditions, road features, and accident timings.

Tools Used:

- Python
- Apache PySpark
- Databricks
- Pandas (where required)
- CSV and Parquet file formats

Data Processing Steps:

The following operations were performed as part of this project:

Data Loading: Imported the large CSV dataset into Databricks using PySpark.

Data Understanding: Examined the dataset structure, columns, records, and schema.

Schema Validation: Used StructType and StructField to define and validate the data types.

Corrupt Record Detection: Identified malformed records using Spark CSV reading options.

Data Quality Analysis: Checked missing values, duplicate records, and invalid values.

Data Cleaning: Removed unnecessary spaces and corrected inconsistent values.

Data Transformation: Renamed columns, extracted date and time information, and created new useful columns.

Missing Value Handling: Handled missing categorical values and retained numeric nulls where appropriate.

Duplicate Removal: Identified and removed duplicate accident records.

Data Analysis: Analyzed accidents based on severity, state, year, weather conditions, and time.

Data Validation: Checked the final schema, record count, null values, and duplicates.


Output Storage:

After completing the cleaning and transformation process, the final processed dataset was saved in Parquet format.
Parquet provides efficient storage, compression, and faster data access compared to CSV. The saved dataset was read again to verify its schema and record count.

Key Insights:

The processed dataset can help understand:
Accident distribution across different states.
Accident severity patterns.
Year-wise accident trends.
Weather conditions associated with accidents.
Accident frequency based on time and day.

Conclusion

This project demonstrates the use of Apache PySpark for large-scale data processing. Through data cleaning, transformation, validation, and analysis, the project converts raw accident data into a structured and useful dataset.
It also provides practical experience in handling large datasets and storing processed data efficiently using arquet format.
