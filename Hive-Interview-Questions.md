### 1- Is Hive suitable to be used for OLTP systems? Why?

No. It is not suitable for OLTP systems since it does not offer insert and update at the row level.

**Note** OLTP => Online Transaction Processing (OLTP). The term transaction denotes an atomic change of state.

### 2- Where does the data of a Hive table gets stored?

In a HDFS directory. The Hive table is stored by default only. Moreover, by specifyig the desired directory in ```hive.metastore.warehouse.dir``` configuration parameter present in the hive-site.xml

### 3- What is a metastore in Hive?

Basically, to store the metadata information in the Hive we use Metastore.

### 4- Why dos Hive not store metadata information in HDFS?

Using RDBMS instead of HDFS, Hive stores metadata information in the metastore. Basically, to achieve low latency we use RDBMS. Because HDFS read/write operations are time-consuming processes.

### 5- What is the difference between the external table and managed table?

**Managed Table**: If you drop a managed table the metadata information along with the table data is deleted from the Hive warehouse directory.

**External Table**: Hive just deletes the metadata information regarding the table, but the table data stored in HDFS remeinds untoched.

### 6- When should we use SORT BY instead of ORDER BY?

We should use SORT BY when we have to sort huge datasets. The reason is SORT BY clause sorts the data using multiple reducers. ORDER BY sorts all of the data together using a single reducer. Hence, using ORDER BY will take a lot of time to execute a large number of inputs.

### 7- What are partitions in Hive?

It is a way of dividing a table into related parts based on the values of the selected **partitioned columns** such as date, city, department. Using a partition it is easy to query a portion of the data.

Tables or partitions are sub-divided into buckets, to provide extra structure to the data that may be used for more efficient querying. Bucketing works based on the value of hash function of some column of a table.

For example, a table named Tab1 contains employee data such as id, name, dept, and yoj (i.e., year of joining). Suppose you need to retrieve the **details of all employees who joined in 2012**. A **query searches the whole table for the required information**. However, if you **partition the employee data** with the **year** and **store** it in a **separate file**, it reduces the query processing time. The following example shows how to partition a file and its data:

*/tab1/employeedata/filecombined*
```
id, name, dept, yoj
1, gopal, TP, 2012
2, kiran, HR, 2012
3, kaleel,SC, 2013
4, Prasanth, SC, 2013
```

The above data is partitioned into two files using year:

*/tab1/employeedata/2012/file2*
```
1, gopal, TP, 2012
2, kiran, HR, 2012
```

*/tab1/employeedata/2013/file3*
```
3, kaleel,SC, 2013
4, Prasanth, SC, 2013
```

Summary:<br>
* In non-partitioned tables all queries have to scan all files in the directory.<br>
* Partitions are actually horizontal slices of data that allow larger sets of data to be separated into more manageable chunks.<br>

**<u>Dynamic and Statis Partitioning in Hive</u>**

**Static Partitioning in Hive**

In the static partitioning mode, you can insert or input the data files individually into a partition table. You can create new partitions as needed, and define the new partitions using the ADD PARTITION clause.

While loading data, you need to specify which partition to store the data in. This means that with each load, you need to specify the partition column value. Optionally you can specify as well the directory location

```SQL
ALTER TABLE accounts 
ADD PARTITION (accounts_date='2016-30-02')
LOCATION '/accounts/y2016';
```

**Dynamic Partitioning in Hive**

With dynamic partitioning in hive, partitions get created automatically at load times. New partitions can be created dynamically from existing data.

Partitions are automatically created based on the value of the last column. If the partition does not already exist, it will be created. In case the partition exists, it will be overwritten by the OVERWRITE keyword as shown in the below example.

```SQL
INSERT OVERWRITE TABLE accounts_by_state
PARTITION (state)
SELECT cust_id, fname, lname, address, city
FROM accounts;
```

As you see in the example, a partition is being overwritten. When you have a large amount of data stored in a table, then the dynamic partition is suitable.

**Note:** By default, dynamic partitioning is disabled in HIVE to prevent accidental partition creation. Enable the following settings to use dynamic partitioning:

```SQL
SET hive.exec.dynamic.partition=true;
SET hive.exec.dynamic.partition.mode=nonstrict;.
```

**Partitions Commands**

* 1- ```SHOW``` the partitions of a partitioned table

```SQL
SHOW PARTITIONS account;
```

* 2- ```DROP``` a partition of a partitioned table

```SQL
ALTER TABLE accounts
DROP PARTITION IF EXISTS (accounts date='2016-30-02');
```

* 3- ```REANMING``` a partition of a partitioned table

```SQL
ALTER TABLE employee PARTITION (year='1203')
RENAME TO PARTITION (Yoj='1203'),
```

**When to use Partitioning?**

* Reading the entire data set takes too long
* Queries almost always filter on the partition columns
* There are a reasonable number of different values for partition columns

**When should you avoid partitioning?**

* Avoid partition on columns that have too many unique rows
* Be cautious while creating a dynamic partition as it can lead to a high number of partitions
* Try to limit partition to less than 20K

### 8- Bucketing in Hive

It is recommended to segregate HIVE table data into multiple files only when there is a limited number of partitions. However, there may be instances where partitioning the tables results in a large number of partitions.

This is where the concept of bucketing comes in. Bucketing is an optimization technique similar to partitioning. You can use bucketing if you need to run queries on columns that have huge data, which makes it difficult to create partitions. The Bucketing optimization technique in Hive can be shown in the following diagram:

<img src="/ignacio-alorre/Hive/blob/master/_Img/bucketing.png" alt="bucketing" width="800"/>

**What do buckets do?**

The distribute the data load into a user-dfined set of clusters by calculating the hash code of the key mentioned in the query.

```SQL
CREATE TABLE page_views(user_id INT, session_id BIGINT, url STRING)
PARTITIONED BY (day INT)
CLUSTERED BY (user_id) INTO 100;
```

As per the syntax, the data would be classified depending on the hash number of user underscore id into 100 buckets.

The processor will first calculate the hash number of the user underscore id in the query and will look for only that bucket.

### 9- Built-in functions of Hive

Basic Hive has the following categories of built-in functions

* **Mathematical**: For mathematical operations, you can use the examples of the round, floor, and so on.

* **Collection**: For collections, you can use size, map keys, and so on.

* **Type conversion**: For data type conversions, you can use a cast.

* **Date**: For dates, use the following APIs like a year, datediff, and so on.

* **Conditional**: For conditional functions, use if, case, and coalesce.

* **String**: For string files, use length, reverse, and so on.

HiveQL functions

* WHERE
* GROUP
* SORT
* JOIN

### 10- What is the significance of the line?
```
set hive.mapred.mode = strict
```

It sets the mapreduce jobs to strict mode. By which the queries on partitioned tables can not run without a WHERE clause. This prevents very large job running for long time.

### 11- How do you check if a particular partition exists?

This can be done with following query

```
SHOW PARTITIONS table_name PARTITION(partitioned_column='partition_value')
```

### 12- Write a query to insert a new column(new_col INT) into a hive table(htab) at a position before an existing column(x_col)

```SQL
ALTER TABLE table_name
CHANGE COLUMN new_col  INT
BEFORE x_col
```

### 13- Does the archiving of Hive tables give any space saving in HDFS?

No. It only reduces the number of files which becomes easier for namenode to manage.

### 14- 

**Sources**

* https://www.tutorialspoint.com/hive/hive_partitioning.htm
* https://www.simplilearn.com/advanced-hive-concept-and-data-file-partitioning-tutorial