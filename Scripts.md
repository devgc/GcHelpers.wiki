# Scripts
Here are a set of scripts that utilize some gchelper libs.
## SQLiteQuery.py
This script can be used to leverage user defined SQLite functions.

```
usage: SQLiteQuery.py [-h] -d DATABASE -q QUERYFILE -o OUTFILE

SQLiteQuery

optional arguments:
  -h, --help            show this help message and exit
  -d DATABASE, --database DATABASE
                        Database to query
  -q QUERYFILE, --queryfile QUERYFILE
                        SQL File
  -o OUTFILE, --outfile OUTFILE
                        Results File
```
## SQLiteToXlsx.py
This tool can be used to create XLSX reports from a database defined by a YAML file. See the YAML Template structure [here](https://github.com/devgc/GcHelpers/wiki/XLSX-Templates).

You can generate reports from one template, or, for a folder of templates. If you specify a template with [_-t | --templatefile_] you must choose an output file [_--outfile_]. If you specify a folder of templates with [_-f | --templatefolder_] you must choose an output file [_--outfolder_].
```
usage: SQLiteToXlsx.py [-h] -d DATABASE [-t TEMPLATEFILE] [-f TEMPLATEFOLDER]
                       [--outfile OUTFILE] [--outfolder OUTFOLDER]

SQLiteToXlsx.py

optional arguments:
  -h, --help            show this help message and exit
  -d DATABASE, --database DATABASE
                        Database to query
  -t TEMPLATEFILE, --templatefile TEMPLATEFILE
                        Template File
  -f TEMPLATEFOLDER, --templatefolder TEMPLATEFOLDER
                        Folder of Template Files
  --outfile OUTFILE     XLSX Output File
  --outfolder OUTFOLDER
                        XLSX Output Folder
```
## UpdateGeoIpDb.py
This script will download a copy of the GeoLite database and allow for the use of GeoIP functionality for any helper.
```
UpdateGeoIpDb.py
```