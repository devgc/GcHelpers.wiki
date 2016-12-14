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
workbook_name: 'ApplicationResourceUsage.xlsx'
#The worksheet/tab to create the report in#
worksheet_name: 'ApplicationResourceUsage'
#If you want to freeze panes#
freeze_panes:
    row: 1
#If you want to special format columns#
xlsx_column_formats:
    1: 
        column_type: datetime
        strptime: '%Y-%m-%d %H:%M:%S'
        format: {'num_format': 'mm/dd/yyyy hh:mm:ss'}
#The SQLite Query to run#
sql_query: |
    SELECT
    SruDbIdMapTable.IdBlob AS ApplicationName,
    ApplicationResourceUsageProvider.TimeStamp,
    ApplicationResourceUsageProvider.UserId,
    ApplicationResourceUsageProvider.ForegroundBytesRead,
    ApplicationResourceUsageProvider.ForegroundBytesWritten,
    ApplicationResourceUsageProvider.ForegroundNumReadOperations,
    ApplicationResourceUsageProvider.ForegroundNumWriteOperations,
    ApplicationResourceUsageProvider.ForegroundNumberOfFlushes,
    ApplicationResourceUsageProvider.BackgroundBytesRead,
    ApplicationResourceUsageProvider.BackgroundBytesWritten,
    ApplicationResourceUsageProvider.BackgroundNumReadOperations,
    ApplicationResourceUsageProvider.BackgroundNumWriteOperations,
    ApplicationResourceUsageProvider.BackgroundNumberOfFlushes,
    ApplicationResourceUsageProvider.AppId
    FROM
    ApplicationResourceUsageProvider
    INNER JOIN SruDbIdMapTable ON ApplicationResourceUsageProvider.AppId = SruDbIdMapTable.IdIndex
    ORDER BY ApplicationName
```