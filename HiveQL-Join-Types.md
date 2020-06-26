## Different types of Joins in HiveQL

We start with the following two tables:

**<u>Customers</u>**<br>
<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/cust.png" alt="cust" width="800"/>

**Note** there is a duplicated record in this table

**<u>Segments</u>**<br>
<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/seg.png" alt="seg" width="200"/>

### 1- Join

Only elements which are present in both tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>

### 2- Full Join

All the records in both tables, where there is not a join attribute (```segment```) missing fields are filled as ```null```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j2.png" alt="j2" width="300"/>

```sql
select c.*, o.discount from
D_customer c full join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join2.png" alt="join2" width="800"/>

### 3- Left Outer Join

All elements in the table of the left will appear in the result. Where there is a match in the join key (```segment```), the record is 
enriched with attributes from the right table. Where there is no match missing values are filled with ```null```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j2.png" alt="j2" width="300"/>

```sql
select c.*, o.discount from
D_customer c left outer join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join2.png" alt="join2" width="800"/>

### Left Outer Join with Exclusion

Will result in those rows from the left table which join key (```segment```) is not present in the right table

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>

### Join

Only elements which are present in both tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>

### Join

Only elements which are present in both tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>

### Join

Only elements which are present in both tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>