## Different types of Joins in HiveQL

[Source Code](https://github.com/ignacio-alorre/Hive/blob/master/HiveJoins.hql)

We start with the following two tables:

**<u>Customers</u>**<br>
**Note**: There is a duplicated record in this table<br>
<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/cust.png" alt="cust" width="700"/>



**<u>Segments</u>**<br>
**Note**: There is one record with ```null``` value for the join key (```segment```) and two records with same join key
<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/seg.png" alt="seg" width="700"/>

### 1- Join

Returns only elements which join key (```segment```) is present in both tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>

### 2- Full Join

Returns all the records from both tables. Those rows without a join key (```segment```) in both tables will fill missing fields with ```null```.

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j2.png" alt="j2" width="300"/>

```sql
select c.*, o.discount from
D_customer c full join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join2.png" alt="join2" width="800"/>

### 3- Left Outer Join

Returns all elements from the left table. Where there is a match in the join key (```segment```) between both table, the record is 
enriched with attributes from the right table. Where there is no match, missing values are filled with ```null```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j3.png" alt="j3" width="300"/>

```sql
select c.*, o.discount from
D_customer c left outer join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join3.png" alt="join3" width="800"/>

### 4- Left Outer Join with Exclusion

Returns those rows from the left table which join key (```segment```) is not present in the right table

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j4.png" alt="j4" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
where o.segment is null
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join4.png" alt="join4" width="800"/>


### 5- Right Outer Join

Returns all elements from the right table. Where there is a match in the join key (```segment```) between both table, the record is 
enriched with attributes from the left table. Where there is no match, missing values are filled with ```null```


<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j5.png" alt="j5" width="300"/>

```sql
select c.*, o.discount from
D_customer c right outer join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join5.png" alt="join5" width="800"/>

### 6- Right Outer Join with Exclusion

Returns those rows from the right table which join key (```segment```) is not present in the left table

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j6.png" alt="j6" width="300"/>

```sql
select c.*, o.* from
D_customer c right outer join D_offers o
on c.segment = o.segment
where c.segment is null
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join6.png" alt="join6" width="800"/>

### 7- Full Outer Join with Exclusion

Only elements which join key (```segment```) is present in just one of the tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j7.png" alt="j7" width="300"/>

```sql
select c.*, o.discount from
D_customer c full outer join D_offers o
on c.segment = o.segment
where o.segment is null
or c.segment is null
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join7.png" alt="join7" width="800"/>