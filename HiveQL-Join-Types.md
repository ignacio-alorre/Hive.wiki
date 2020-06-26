## Different types of Joins in HiveQL

We start with the following two tables:

**<u>Customers</u>**<br>
<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/cust.png" alt="cust" width="800"/>

Note that this table have one record duplicated

and

**<u>Segments</u>**<br>
<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/seg.png" alt="seg" width="200"/>

### Join

Only elements which are present in both tables

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/j1.png" alt="j1" width="300"/>

```sql
select c.*, o.discount from
D_customer c join D_offers o
on c.segment = o.segment
```

<img src="/ignacio-alorre/Hive/blob/master/_Img/joins/join1.png" alt="join1" width="800"/>