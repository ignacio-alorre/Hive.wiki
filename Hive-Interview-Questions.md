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

****

**Sources**

* https://www.tutorialspoint.com/hive/hive_partitioning.htm