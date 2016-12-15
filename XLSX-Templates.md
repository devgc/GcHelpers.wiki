# XLSX Templates
**Template structure is currently under development and are likely to change.**

These templates are used to create customized reports based off of SQL queries.

See [SQLiteToXlsx.py](https://github.com/devgc/GcHelpers/blob/master/scripts/SQLiteToXlsx.py) for example on how to use XlsxHandler.

## Workbook structure
```yaml
workbook_name: 'THE NAME OF THE WORKBOOK TO CREATE'
worksheets: [ # List of worksheet structures
    WORKSHEET_STRUCT,
    WORKSHEET_STRUCT,
]
```
## Worksheet structure
Currently there are two worksheet types. _'records'_ and _'chart'_. A _'records'_ sheet must always come before the pivot _chart_ using those records.
```yaml
- worksheet_name: 'Records'
  worksheet_type: 'records'
  attributes: ATTRIBUTES_RECORDS

- worksheet_name: 'PivotTest'
  worksheet_type: 'chart'
  attributes: ATTRIBUTES_CHART
```

## Attributes for records spreadsheet

### Required Keys
- sql_query - The SQLite query that populates the records.

### Supported Keys
- freeze_panes - used in freeze_panes()
- xlsx_column_formats - custom column formats [TODO]

### Full Records Worksheet Example
```yaml
- worksheet_name: 'ForegroundAppUsage'
  worksheet_type: 'records'
  attributes:
    freeze_panes:
        row: 1
    xlsx_column_formats:
        0:
            column_type: datetime
            strptime: '%Y-%m-%d %H:%M:%S'
            format: {'num_format': 'mm/dd/yyyy hh:mm:ss'}
    sql_query: |
        SELECT
        ApplicationResourceUsageProvider.TimeStamp,
        ApplicationResourceUsageProvider.AppId,
        sum(ApplicationResourceUsageProvider.ForegroundCycleTime) AS FgdCyclTime,
        sum(ApplicationResourceUsageProvider.ForegroundBytesRead) AS FgdBytesRd,
        sum(ApplicationResourceUsageProvider.ForegroundBytesWritten) AS FgdBytesWrit,
        sum(ApplicationResourceUsageProvider.ForegroundNumReadOperations) AS FgdNumRdOper,
        sum(ApplicationResourceUsageProvider.ForegroundNumWriteOperations) AS FgdNumWritOper,
        SruDbIdMapTable.IdBlob
        FROM ApplicationResourceUsageProvider
        LEFT JOIN SruDbIdMapTable ON
        ApplicationResourceUsageProvider.AppId = SruDbIdMapTable.IdIndex
        GROUP BY ApplicationResourceUsageProvider.AppId HAVING FgdCyclTime != 0
        ORDER BY FgdCyclTime DESC;
```

## Attributes for chart spreadsheet
This section will require some understanding of the [xlsxwriter chart api](http://xlsxwriter.readthedocs.io/chart.html).

```yaml
- worksheet_name: 'PivotTest'
  worksheet_type: 'chart'
  attributes:
    insert_cell: 'A1'
    chart:
      type: 'column'
      subtype: 'stacked'
    legend:
      position: 'right'
    series:
      - ATTRIBUTES_SERIES
      - ATTRIBUTES_SERIES
```

## Attributes for series
these attributes are key value pairs for supported options by the [add_series() method](http://xlsxwriter.readthedocs.io/chart.html#add_series). If the value is a string, it will be replaced with ```string = string.format(**WORKSHEET_BOUNDARIES)``` where _WORKSHEET_BOUNDARIES_ is a dictionary containing the following dictionary struct with the key of the record sheet's name.
```python
{
  'StartRow': int,
  'EndRow': int,
  'StartColumn': int,
  'EndColumn': int
}
```
This is available so that we can specify data ranges within _'values'_ or _'categories'_ of a series:
```yaml
series:
  - name: 'ForegroundAppUsage!$D$1'
    categories: 'ForegroundAppUsage!$B$1:$B${ForegroundAppUsage[EndRow]}'
    values: '=(ForegroundAppUsage!$D$1:$D${ForegroundAppUsage[EndRow]})'
  - name: 'ForegroundAppUsage!$E$1'
    categories: 'ForegroundAppUsage!$B$1:$B${ForegroundAppUsage[EndRow]}'
    values: '=(ForegroundAppUsage!$E$1:$E${ForegroundAppUsage[EndRow]})'
```

### Required Keys
- chart - calls _add_chart()_ with this value
- series - a list of series paramaters used with _add_series()_
- insert_cell - The location where to insert the chart

### Supported Keys
- style - calls _set_style()_ with this value.
- plotarea - calls _set_plotarea()_ with this value.
- title - calls _set_title()_ with this value.
- legend - calls _set_legend()_ with this value.
- size - callse _set_size()_ with this value.
- x_axis - calls _set_x_axis()_ with this value.
- y_axis - calls _set_y_axis()_ with this value.
- y2_axis - calls _set_y2_axis()_ with this value.

## Full Chart Worksheet Example
```yaml
- worksheet_name: 'PivotTest'
  worksheet_type: 'chart'
  attributes:
    insert_cell: 'A1'
    chart:
      type: 'column'
      subtype: 'stacked'
    legend:
      position: 'right'
    size:
      x_scale: 50
      y_scale: 2
    series:
      - name: 'ForegroundAppUsage!$D$1'
        categories: 'ForegroundAppUsage!$B$1:$B${ForegroundAppUsage[EndRow]}'
        values: '=(ForegroundAppUsage!$D$1:$D${ForegroundAppUsage[EndRow]})'
      - name: 'ForegroundAppUsage!$E$1'
        categories: 'ForegroundAppUsage!$B$1:$B${ForegroundAppUsage[EndRow]}'
        values: '=(ForegroundAppUsage!$E$1:$E${ForegroundAppUsage[EndRow]})'
```

# Full Example
```yaml
### A Report Tempate ###
#The XLSX report to use#
workbook_name: 'ForegroundAppUsage.xlsx'
worksheets:
  #The worksheet/tab to create the report in#
  - worksheet_name: 'ForegroundAppUsage'
    worksheet_type: 'records'
    attributes:
      #If you want to freeze panes#
      freeze_panes:
          row: 1
      #If you want to special format columns#
      xlsx_column_formats:
          0:
              column_type: datetime
              strptime: '%Y-%m-%d %H:%M:%S'
              format: {'num_format': 'mm/dd/yyyy hh:mm:ss'}
      #The SQLite Query to run#
      sql_query: |
          SELECT
          /* ForegroundAppUsage */
          ApplicationResourceUsageProvider.TimeStamp,
          ApplicationResourceUsageProvider.AppId,
          sum(ApplicationResourceUsageProvider.ForegroundCycleTime) AS FgdCyclTime,
          sum(ApplicationResourceUsageProvider.ForegroundBytesRead) AS FgdBytesRd,
          sum(ApplicationResourceUsageProvider.ForegroundBytesWritten) AS FgdBytesWrit,
          sum(ApplicationResourceUsageProvider.ForegroundNumReadOperations) AS FgdNumRdOper,
          sum(ApplicationResourceUsageProvider.ForegroundNumWriteOperations) AS FgdNumWritOper,
          BasenameN(SruDbIdMapTable.IdBlob,2) AS Name,
          SruDbIdMapTable.IdBlob AS Fullpath
          /* SruDbIdMapTable.IdIndex  */
          FROM ApplicationResourceUsageProvider
          LEFT JOIN SruDbIdMapTable ON
          ApplicationResourceUsageProvider.AppId = SruDbIdMapTable.IdIndex
          GROUP BY ApplicationResourceUsageProvider.AppId HAVING FgdCyclTime != 0
          ORDER BY FgdCyclTime DESC;
  - worksheet_name: 'PivotTest'
    worksheet_type: 'chart'
    attributes:
      insert_cell: 'A1'
      chart:
        type: 'column'
        subtype: 'stacked'
      legend:
        position: 'left'
      size:
        x_scale: 50
        y_scale: 2
      series:
        - name: 'ForegroundAppUsage!$D$1'
          categories: 'ForegroundAppUsage!$H$1:$H${ForegroundAppUsage[EndRow]}'
          values: '=(ForegroundAppUsage!$D$1:$D${ForegroundAppUsage[EndRow]})'
        - name: 'ForegroundAppUsage!$E$1'
          categories: 'ForegroundAppUsage!$H$1:$H${ForegroundAppUsage[EndRow]}'
          values: '=(ForegroundAppUsage!$E$1:$E${ForegroundAppUsage[EndRow]})'
```