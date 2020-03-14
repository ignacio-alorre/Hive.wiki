Main Types of Join

**<u>INNER JOIN</u>**

Select records that have matching in both tables

**<u>LEFT JOIN (LEFT OUTER JOIN)</u>**

Returns all the values from the left table, plus the matched values from the right table, or NULL in case of no matching join predicative

**<u>RIGHT JOIN (RIGHT OUTER JOIN)</u>**

Returns all the values from the right table, plus the matched values from the left table, or NULL in case of no matching join predicate.

**<u>FULL JOIN (FULL OUTER JOIN)</u>**

Selects all records that match either left or right table records

**<u>LEFT SEMI JOIN</u>**

Only returns the records from the left-hand table.

## Examples

```SQL
select * from customers;
```

```
 customers.id customers.name
 1 John
 2 Kevin
 19 Alex
 3 Mark
 4 Jenna
 5 Robert
 6 Zoya
 7 Sam
 8 George
 9 Peter
```

### 