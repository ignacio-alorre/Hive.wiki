Usually Big Data Pipelines receive data in human readable format like JSON, XML and CSV. But storing data in those Raw formats is terribly inefficient/ Plus, those file formats cannot be stored in a parallel manner.

There are three optimized file formats for use in Hadoop clusters:
* Optimized Row Columnar (ORC)
* Avro 
* Parquet

## Overview of the three formats

### Parquet

<img src="/ignacio-alorre/Hive/blob/master/_Img/misc/parquet.png" alt="parquet" width="500"/>

**<u>Features</u>**

* Column-oriented (store data in columns): column-oriented data stores are optimized for read-heavy analytical workloads
* High compression rates (up to 75% with Snappy compression)
* Only required columns would be fetched/read (reducing the disk I/O)
* Can be read and write using Avro API and Avro Schema
* Support predicate pushdown (reducing disk I/O cost)

### Avro

<img src="/ignacio-alorre/Hive/blob/master/_Img/misc/avro.png" alt="avro" width="500"/>

**<u>Features</u>**

* Row-based (store data in rows): row-based databases are best for write-heavy transactional workloads
* Support serialization
* Fast binary format
* Support block compression and splittable
* Support schema evolution (the use of JSON to describe the data, while using binary format to optimize storage size)
* Stores the schema in the header of file so data is self-describing.

### ORC

<img src="/ignacio-alorre/Hive/blob/master/_Img/misc/orc.png" alt="orc" width="500"/>

**<u>Features</u>**

* Column-oriented (store data in columns): column-oriented data stores are optimized for read-heavy analytical workloads
* High compression rates (ZLIB)
* Hive type support (datetime, decimal, and the complex types like struct, list, map, and union)
* Metadata stored using Protocol Buffers, which allows addition and removal of fields
* Compatible on HiveQL
* Support serialization

## Similarities and Differences

### What is Common

* The three formats are optimized for storage on Hadoop and provide some degree of compression. 
* Are machine-readable binary formats, which is to say that the files look like gibberish to humans
* Files stored in these formats can be split across multiple disks, which lends themselves to scalability and parallel processing. You cannot split JSON and XML files, and that limits their scalability and parallelism.
* All three formats carry the data schema in the files themselves, which is to say they’re self-described. You can take an ORC, Parquet, or Avro file from one cluster and load it on a completely different machine, and the machine will know what the data is and be able to process it.
* Are on-the-wire formats, which means you can use them to pass data between nodes in your Hadoop cluster.


### What is Different

**How they store the data**

* **ORC** and **Parquet**: Store data in columns-oriented. Are optimized for read-heavy analytical workloads
* **Avro**: Stores data in row-based format. Are best for write-heavy transactional workloads

The reason why column-oriented format is good for analytical workloads is that in the query you need to analyze you are only select from a table 3 out of 100 columns, then you will not need to touch the data in the other  97 columns. If you were row by row, you will need to do the operation on all the rows of the entire dataset.

However, if your use case is more in the line of retrieving all rows from the table, like to display all available products, that would be a SQL row-based query, and row based format will be more efficient.

Because of the way the data is optimized for fast retrieval column-based stores offer higher compression rates than the row-based format. Let's use as an example an scenario where you are collecting massive amounts of data, like IoT, columnar-oriented format stores all those values with the same type next to each other, which allows you to do more efficient compression on them than if you're storing rows of data.

Another aspect to consider is support for schema evolution, or the ability for the file structure to change over time. Among the two columnar formats, ORC offers better schema evolution. However Avro offers superior schema evolution thanks to its innovative use of JSON to descrbe the data, while using binary format to optimize storage size.

### Matching Use Cases

As a first approach:

* **row-based**: If data is wide (it has a large number of attributes) and is write-heavy
* **column-based**: If data is narrow (has a small number of attributes) and is read-heavy

Sometimes Hadoop users may be committed to a column-based format (ORC or Parquet) but as they start getting into a project, the I/O pattern starts to shift towards a more write-heavy presence. In that case, it might be better to switch over to doing row-based storage (Avro) but add indexes that provide better read performance.

<img src="/ignacio-alorre/Hive/blob/master/_Img/misc/formats.png" alt="formats" width="700"/>

**Sources**

* https://www.nexla.com/resource/introduction-big-data-formats-understanding-avro-parquet-orc/
* https://medium.com/@oswin.rh/parquet-avro-or-orc-47b4802b4bcb
* https://cwiki.apache.org/confluence/display/Hive/LanguageManual+ORC
* http://parquet.apache.org/
* https://avro.apache.org/
