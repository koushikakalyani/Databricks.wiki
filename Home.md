Welcome to the Databricks wiki!

# Read and Write files on Databricks

## Get current working directory: 
To get the current working directory

`import os`
`os.getcwd()`
 
 
## Reading File from FileStore:
 
To read a file (csv, or any other format) from the filestore into databricks notebook, excute the following command:

`# File location and type`
`file_location = "/FileStore/tables/samplefile.csv"`
`file_type = "csv"`

`# CSV options`
`infer_schema = "true"             #identifies the data types `
`first_row_is_header = "true"      #converts the first row as headers`
`delimiter = ","                   #delimiter value`

`# The applied options are for CSV files. For other file types, these will be ignored.`
`df = spark.read.format(file_type) \`
  `.option("inferSchema", infer_schema) \`
  `.option("header", first_row_is_header) \`
  `.option("sep", delimiter) \`
  `.load(file_location)`

`display(df)`
 
 
## Conversion between Spark and Pandas DataFrames:
 
This is done using arrow optimization in Spark:

`import numpy as np`
`import pandas as pd`

`# Enable Arrow-based columnar data transfers`
`spark.conf.set("spark.sql.execution.arrow.enabled", "true")`

`# Generate a Pandas DataFrame`
`pdf = pd.DataFrame(np.random.rand(100, 3))`

`# Create a Spark DataFrame from a Pandas DataFrame using Arrow`
`df = spark.createDataFrame(pdf)`
`type(df)`

`# Convert the Spark DataFrame back to a Pandas DataFrame using Arrow`
`result_pdf = df.select("*").toPandas()`
`type(result_pdf)`
 
 
## Write a Spark SQL dataframe to as a CSV file to DBFS file storage:
 
To write a spark SQL dataframe to DBFS as a CSV file use:
`spark_df.coalesce(1).write.format("com.databricks.spark.csv").option("header","true").save("dbfs:/container_name/folder_name/Sub_folder/ResultFileName.csv")`
The function coalesce helps us write the dataframe into a single csv file instead of partitioning it into different small csvs. 
 
 
 
# Save and Load a model from Databricks notebook to Azure Storage Explorer (DBFS)

## Saving a trained model to DBFS:
 
Save a model using pickle: 
`import pickle`
`filename='model.sav'`

`pickle.dump(classificationModel, open(filename, 'wb'))`
 
The model gets saved in the databricks driver: 
`#Check file from the spark driver where model got saved. Check files in the databricks driver`
`display(dbutils.fs.ls("file:/databricks/driver"))`
 
Copy this saved object from databricks-driver to a folder in the DBFS: 
`dbutils.fs.cp("file:/databricks/driver/model.sav", "dbfs:/mnt/container_name/folder_name/Sub_folder/model.sav")`
 
 
## Load a saved model from DBFS into databricks notebook:
 
To load a saved model into databricks from Azure Storage Explorer: 
`import os`
`import pickle`
`import pandas as pd`

## #Load a model
`fileloc = "dbfs:/mnt/container_name/folder_name/Sub_folder/model.sav"`
`trained_model = pickle.load(open(fileloc, 'rb'))`
 
 
# Databricks File System Utilities (dbutils)
 
## File System Utilities:
 
List contents of a directory:
`dbutils.fs.ls("/databricks-datasets")`
 
Copy a file or directory, possibly across File systems: 
`dbutils.fs.cp("from_file_path", "to_file_path")`
 
Moves a file or directory, possibly across File systems: 
`dbutils.fs.mv("from_file_path", "to_file_path")`
 
Removes a file or directory: 
`dbutils.fs.rm("file or directory path")`
 
Makes the directory specified in the path, also possibly making Parent directories in the path if not already present:
`dbutils.fs.mkdir("directory path specified")`
 