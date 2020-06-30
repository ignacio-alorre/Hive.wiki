Windowing allows you to create a window on a set of data further allowing aggregation surrounding that data.

### Windowing functions
* LEAD
  * The number of rows to lead can optionally be specified. By default it is one row
  * Returns null when the lead for the current row extends beyond the end of the window

* LAG
  * The number of rows to lag can optionally be specified. By default it is one row
  * Returns null when the lag for the current row extends before the beginning of the window

* FIRST VALUE
  * This takes at most two parameters. The first parameter is the column for which you want the first value, the second (optional) parameter must be a boolean which is false by default. If set to true it skips null values

* LAST_VALUE
  * This takes at most two parameters. The first parameter is the column for which you want the last value

TODO: Also revise this

**Sources**
* https://acadgild.com/blog/windowing-functions-in-hive
* https://docs.cloudera.com/HDPDocuments/HDP2/HDP-2.0.0.2/ds_Hive/language_manual/ptf-window.html
* https://cwiki.apache.org/confluence/display/Hive/LanguageManual+WindowingAndAnalytics
* https://towardsdatascience.com/crack-sql-interviews-6a5fc90ec763