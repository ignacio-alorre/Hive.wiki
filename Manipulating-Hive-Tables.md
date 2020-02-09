## 1- Creating a Hive table on Avro files

```sql
CREATE External TABLE IF NOT EXISTS exampleTb
STORED AS AVRO
LOCATION '/data/raw/example/full/'
TBLPROPERTIES ('avro.schema.url'='hdfs:////apps/conf/avro/raw/example/example_schema.avsc');
```

## 2- Creating a Hive table on Parquet Files

## 3- Creating a Hive table wrapping full & incremental

The scenario is as follows: there was an initial load of data with all the historical files, which were placed under a subdirectory named ```full```. Then everyday new data is coming to the table in an incremental way. This data is stored under ```incremental```, and it is placed in an independent directory based on the ingestion date, for example ```dd-MM-yyyy```. For example:

```
/data/raw/example/full
/data/raw/example/incremental/01-01-2020
/data/raw/example/incremental/02-01-2020
/data/raw/example/incremental/03-01-2020
...
```

We need to set the following flags, so the table look for the avro files nested under the root directory given when creating the hive table ```/data/raw/```

```sql
set hive.mapred.supports.subdirectories=TRUE;
set mapred.input.dir.recursive=TRUE;

CREATE External TABLE IF NOT EXISTS exampleTb
STORED AS AVRO
LOCATION '/data/raw/example/'
TBLPROPERTIES ('avro.schema.url'='hdfs:////apps/conf/avro/raw/example/example_schema.avsc');
```
 