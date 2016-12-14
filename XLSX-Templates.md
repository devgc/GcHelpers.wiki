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

```yaml
worksheet_name: 'Name of the Worksheet'
freeze_panes:
    row: 1 # The row you want to freeze
xlsx_column_formats:
    0: # The column you want to format
        # These are custom types hard coded in to the XlsxHandler to know
        # how to treat this formating. Currently datetime is the only column_type.
        column_type: datetime
        # the strptime is called to transform the string date into a datetime object,
        # thus, the strptime string must match the formatting of the column in the database.
        strptime: '%Y-%m-%d %H:%M:%S'
        # See http://xlsxwriter.readthedocs.io/working_with_dates_and_time.html
        format: {'num_format': 'mm/dd/yyyy hh:mm:ss'}
        #The SQLite Query to run#
        # '|' is YAML for a block of text
        sql_query: | 
            MULTI
            LINE
            SQLITE QUERY;
```

## Example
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
          SruDbIdMapTable.IdBlob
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
      # See http://xlsxwriter.readthedocs.io/chart.html#add_series

      # CHART LAYOUT FUNCTIONS #
      # style: # style
      # style: 12
      # plotarea: # Plotarea
      # title: # Title
      # legend: # legend
      legend:
        position: 'right'
      # x_axis: # x azis
      # y_axis: # y axis
      # y2_axis: # y2 axis

      # Series Data #
      series:
        - name: 'ForegroundAppUsage!$D$1'
          categories: 'ForegroundAppUsage!$B$1:$B${ForegroundAppUsage[EndRow]}'
          values: '=(ForegroundAppUsage!$D$1:$D${ForegroundAppUsage[EndRow]})'
        - name: 'ForegroundAppUsage!$E$1'
          categories: 'ForegroundAppUsage!$B$1:$B${ForegroundAppUsage[EndRow]}'
          values: '=(ForegroundAppUsage!$E$1:$E${ForegroundAppUsage[EndRow]})'
```