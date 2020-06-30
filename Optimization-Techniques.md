### Execution Engine

Using your execution engine as ```tez``` will increase the performance of your hive query. Tez is a new application framework built on Hadoop Yarn, which can execute complex-directed acyclic graphs of general data processing tasks. In many ways, it can be considered to be a much more flexible and powerful successor of the map-reduce framework.

Tez provides developers an API framework to write native YARN applications on Hadoop that bridges the spectrum of interactive and batch workloads. It allows those data access applications to work with petabytes of data over thousands of nodes.

[More About Tez](https://acadgild.com/blog/integrating-apache-tez-with-hadoop)

### Usage of Suitable File format

ORC file format is best suitable for increasing your query performance. It can store data in a more optimized way than other file formats. ORC reduces the size of the original data up to 75%. As a result the speed of data processing also increases. 

An ORC file contains rows in groups called as Stripes along with a file footer. ORC format improves the performance when Hive is processing the data.

### Partitioning

Without partitioning Hive reads all the data in the directory and applies the query logic on it, which can be slow and expensive. However, very often users just need to query a subset of the entire directory, for example rows from a particular department/country or from a particular date. To speed up this sort of queries Hive offers partitions.

**When to use Hive Partitioning:**
When any user wants data contained within a table to be split across multiple sections in hive table. The entries for the various columns of dataset are segregated and stored in their respective partition. When query those datasets, only the required partitions of the table will be retrieved, reducing the execution time.

### Bucketing

Sometimes partitioning is not enough, and one partition remains huge and expensive to handle. To overcome this problem, bucketing allows us to divide table data sets into more manageable parts. The Bucketing concept is based on Hash function, which depends on the type of the bucketing column.

### Use of vectorization

Vectorized query execution improves performance of operations like scans, aggregations, filters and joins, by performing them in batches of 1024 rows at once instead of single row each time. This feature significantly improves query execution time, and is easily enabled with two parameters

```
set hive.vectorized.execution = ture
set hive.vectorized.execution.enabled = true
```
### Cost based optimization

Hive optimizes each query’s logical and physical execution plan before submitting for final execution. These optimizations are not based on the cost of the query

A recent addition to Hive, CBO, performs further optimizations based on query cost, resulting in potentially different decisions: how to order joins, which type of join to perform, degree of parallelism and others. To use CBO, set the following parameters at the beginning of your query:

```
set hive.cbo.enable=true;
set hive.compute.query.using.stats=true;
set hive.stats.fetch.column.stats=true;
set hive.stats.fetch.partition.stats=true;
```

Then, prepare the data for CBO by running Hive’s “analyze” command to collect various statistics on the tables for which we want to use CBO.

### Use of Indexing

Indexing will create a separate table called ```index table``` which acts as a reference for the original one.

If we want to perform queries only on some columns without indexing the queries will be executed on all the columns present in the table.

The major advantage, when we perform a query on a table that has an index, there is no need for the query to scan all the rows in that table?? It checks the index first and then goes to particular column and performs the opertion.

So if we maintain indexes, it will be easier for Hive query to look into the indexes first and then perform the needed operations within less amount of time.

======

### Enable Compression in Hive

Read more about it here: http://hadooptutorial.info/enable-compression-in-hive

### Optimize Joins

**<u>Auto Map Joins</u>**

Auto Map-Join is a very useful feature when joining a big table with a small table (By default ```hive.mapjoin.smalltable.filesize``` value is 25MB). if we enable this feature, the small table will be saved in the local cache on each node, and then joined with the big table in the Map phase. Enabling Auto Map Join provides two advantages. First, loading a small table into cache will save read time on each data node. Second, it avoids skew joins in the Hive query, since the join operation has been already done in the Map phase for each block of data.

Also with ```hive.auto.convert.join.noconditionaltask```. When 3 or more tables are involved in the join condition, using ```hive.auto.convert.join``` hive generates three or more map-side joins with an assumption that all tables are of smaller size. Using ```hive.auto.convert.join.noconditionaltask```, you can combine three or more map-side joins into a single map-side join if size of n-1 table is less than 10 MB. (This rule is defined by ```hive.auto.convert.join.noconditionaltask.size```)

**Outer joins are not always converted to map joins**

* Full outer joins are never converted to map-side joins
* A left-outer join are converted to a map join only if the right table that is to the right side of the join conditions, is lesser than 25 MB in size.
* Similarly, a right-outer join is converted to a map join only if the left table size is lesser than 25 MB.

**Enabling the Auto Map-Join feature [2 Options]**

Setting flags<br>
```
set hive.auto.convert.join=true
set hive.auto.convert.join.noconditionaltask=true
set hive.auto.convert.join.noconditionaltask.size=10000000
```


hive-site.xml<br>
```xml
  <property>
    <name>hive.auto.convert.join</name>
    <value>true</value>
    <description>Whether Hive enables the optimization about converting common join into mapjoin based on the input file size</description>
  </property>
  <property>
    <name>hive.auto.convert.join.noconditionaltask</name>
    <value>true</value>
    <description>
      Whether Hive enables the optimization about converting common join into mapjoin based on the input file size. 
      If this parameter is on, and the sum of size for n-1 of the tables/partitions for a n-way join is smaller than the
      specified size, the join is directly converted to a mapjoin (there is no conditional task).
    </description>
  </property>
  <property>
    <name>hive.auto.convert.join.noconditionaltask.size</name>
    <value>10000000</value>
    <description>
      If hive.auto.convert.join.noconditionaltask is off, this parameter does not take affect. 
      However, if it is on, and the sum of size for n-1 of the tables/partitions for a n-way join is smaller than this size, 
      the join is directly converted to a mapjoin(there is no conditional task). The default is 10MB
    </description>
  </property>
  <property>
    <name>hive.auto.convert.join.use.nonstaged</name>
    <value>false</value>
    <description>
      For conditional joins, if input stream from a small alias can be directly applied to join operator without 
      filtering or projection, the alias need not to be pre-staged in distributed cache via mapred local task.
      Currently, this is not working with vectorization or tez execution engine.
    </description>
  </property>
```

**<u>Skew Joins</u>**

We can enable optimization of skew joins, i.e. imbalanced joins by setting ```hive.optimize.skewjoin``` property to true. Below are the list of properties that can be fine tuned to better optimize the skew joins in hive-site.xml.

```xml

3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
 
  <property>
    <name>hive.optimize.skewjoin</name>
    <value>true</value>
    <description>
      Whether to enable skew join optimization. 
      The algorithm is as follows: At runtime, detect the keys with a large skew. Instead of
      processing those keys, store them temporarily in an HDFS directory. In a follow-up map-reduce
      job, process those skewed keys. The same key need not be skewed for all the tables, and so,
      the follow-up map-reduce job (for the skewed keys) would be much faster, since it would be a
      map-join.
    </description>
  </property>
  <property>
    <name>hive.skewjoin.key</name>
    <value>100000</value>
    <description>
      Determine if we get a skew key in join. If we see more than the specified number of rows with the same key in join operator,
      we think the key as a skew join key. 
    </description>
  </property>
  <property>
    <name>hive.skewjoin.mapjoin.map.tasks</name>
    <value>10000</value>
    <description>
      Determine the number of map task used in the follow up map join job for a skew join.
      It should be used together with hive.skewjoin.mapjoin.min.split to perform a fine grained control.
    </description>
  </property>
  <property>
    <name>hive.skewjoin.mapjoin.min.split</name>
    <value>33554432</value>
    <description>
      Determine the number of map task at most used in the follow up map join job for a skew join by specifying 
      the minimum split size. It should be used together with hive.skewjoin.mapjoin.map.tasks to perform a fine grained control.
    </description>
  </property>
```

**<u>Enable Bucketed Map joins</u>**

If tables are bucketed by a particular column and these tables are being used in joins then we can enable bucketed map join to improve the performance

```xml
  <property>
    <name>hive.optimize.bucketmapjoin</name>
    <value>true</value>
    <description>Whether to try bucket mapjoin</description>
  </property>
  <property>
    <name>hive.optimize.bucketmapjoin.sortedmerge</name>
    <value>true</value>
    <description>Whether to try sorted bucket merge map join</description>
  </property>
```




Tuning up Hive Performance from an Administrative level:<br>
https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.0/performance-tuning/hive_performance_tuning.pdf

**Sources**
* https://acadgild.com/blog/hive-optimization-techniques-with-examples
* http://hadooptutorial.info/hive-performance-tuning/
* https://docs.qubole.com/en/latest/user-guide/engines/hive/hive-mapjoin-options.html