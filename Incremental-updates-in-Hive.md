## Incremental Updates

As per now Hive do not provide insert or update operations.

* The **OVERWRITE** option requires moving the complete record set from source to Hadoop. While this approach may work for smaller data sets, it may be prohibitive at scale.

* The **APPEND** option can limit data movement only to new or updated records. As true Inserts and Updates are not yet available in Hive, we need to consider a process of preventing duplicate records as Updates are appended to the cumulative record set.

## Hive Table Definition Options: External, Local and View

* **External Tables**: Are the combination of Hive table definitions and HDFS managed folders and files. The table definition exists independent from the data, so that, if the table is dropped, the HDFS folders and files remain in their original state.

* **Local Tables**: Are Hive tables that are directly tied to the source data. The data is physically tied to the table definition and will be deleted if the table is dropped.

* **View**: Are created on top of Hive tables. Support the same READ interaction as HIVE tables, yet they do not store any data of their own.

The following process outlines a workflow that leverages all of the above in four steps:

* **Ingest**: Complete (base_table) Base table movement followed by Change (incremental_table) records only

* **Reconcile**: Creating a Single View of Base + Change records (reconcile_view) to reflect the most up-to-date record set.

* **Compact**: Creating a Reporting table (reporting_table) from the reconciled view

* **Purge**: Replacing the Base table with Reporting table contents and deleting any previously processed Change records before the next Data Ingestion cycle.

The tables and views that will be a part of the Incremental Update Workflow are:

**base_table**: A HIVE Local table that initially holds all records from the source system. After the initial processing cycle, it will maintain a copy of the most up-to-date synchronized record set from the source. At the end of each processing cycle, it is overwritten by the reporting_table (as explained in the Step 4: Purge).

**incremental_table**: A HIVE External table that holds the incremental change records (INSERTS and UPDATES) from the source system. At the end of each processing cycle, it is cleared of content (as explained in the Step 4: Purge).

**reconcile_view**: A HIVE View that combines and reduces the base_table and incremental_table content to show only the most up-to-date records. It is used to populate the reporting_table (as explained in Step 3: Compact).

**reporting_table**: A HIVE Local table that holds the most up-to-date records for reporting purposes. It is also used to overwrite the base_table at the end of each processing run.


**Sources**

* https://hadoopgig.blogspot.com/2015/08/incremental-updates-in-hive.html?_sm_au_=iVV77QMnNHts20WjJf17vK0T8QQJ4