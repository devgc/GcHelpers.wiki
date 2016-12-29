# Project Structure
```
ROOT
├───gchelpers
│   ├───db
│   ├───dt
│   ├───ip
│   └───writers
├───geodb
├───licenses
└───scripts
```
# gchelpers
### db [Database Helpers]
### dt [Datetime Helpers]
### ip [IP Helpers]
### writers [Writer Helpers]
# [Scripts](https://github.com/devgc/GcHelpers/wiki/Scripts)
### SQLiteQuery.py
Query SQLite database using custom functions.

### SQLiteToXlsx.py
This tool will create a XLSX based off of a YAML template. See [Template Page](https://github.com/devgc/GcHelpers/wiki/XLSX-Templates) for yaml structure.

### UpdateGeoIpDb.py
Update/Download the GeoLight2 Database from mindmax, available from
<a href="http://www.maxmind.com">http://www.maxmind.com</a>. This will allow for GeoIP2 functionality, which is also needed for some custom SQLite functions.

