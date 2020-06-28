Execution order of a SQL query:

* FROM, JOIN
* WHERE
* GROUP BY
* HAVING
* SELECT
* DISTINCT
* ORDER BY
* LIMIT, OFFSET

Let's use an example to clarify some of this.

<img src="/ignacio-alorre/Hive/blob/master/_Img/misc/ex.png" alt="ex" width="700"/>

```sql
select school_year, student_id, avg(gpa) as gpa_avg 
from gpa_history
where is_required = TRUE
group by school_year, student_id
having avg(gpa) > 3.5
```

Sinve we want to filter out optional courses before computing average GPAs, we need to add the ```WHERE is_required = TRUE``` instead HAVING, because WHERE is executed before GROUP BY and HAVING. The reason why we can not write ```HAVING avg_gpa >= 3.5``` is that ```avg_gpa``` is defined as part of ```SELECT```, so it cannot be referred to in steps executed before SELECT.

 


