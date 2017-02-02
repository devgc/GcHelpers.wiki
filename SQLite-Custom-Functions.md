# SQLite Custom Functions

## Filenames
### Basename(_fullname_)
Returns the basename of the fullname
### BasenameN(_fullname,n_)
Returns the basename and parents back N groups
BasenameN('c:\windows\system32\cmd.exe',1) -> 'system32\cmd.exe'
### Filename Examples
``` SQL
SELECT
'Partition 1\TEST_P1 [NTFS]\[root]\testfolder002\testfolder001\testfile088.png' AS "Filename 1",
Basename(
	'Partition 1\TEST_P1 [NTFS]\[root]\testfolder002\testfolder001\testfile088.png'
) AS "Filename 2",
BasenameN(
	'Partition 1\TEST_P1 [NTFS]\[root]\testfolder002\testfolder001\testfile088.png',
	1
) AS "Filename 3"
```
Filename 1|Filename 2|Filename 3
--- | --- | ---
Partition 1\TEST_P1 [NTFS]\[root]\testfolder002\testfolder001\testfile088.png|testfile088.png|testfolder001\testfile088.png

## Regex
### REGEXP(_pattern,input_)
Returns true/false for pattern match of input
### GetRegMatch(_input,group,pattern_)
Returns first hit.
### GetRegMatchArray(_input,group,pattern_)
Returns JSON array of hits.
## Ip
### GetIpInfo(_ip_address_)
Returns the following info for an IP as JSON: 
```
{
    ip:TEXT
    contienent:TEXT
    country:TEXT
    iso_code:TEXT
}
```
or just the _ip_ attribute if no match was found in the GeoIP database.
## DateTime
### DtFormat(_dtstringin,newformat_)
Takes a datetime string and the desired new format and outputs the reformated string.
### DtFormatTz(dtstringin,newformat,current_tz_str,new_tz_str_)
Takes a datetime string as current_tz_str and the desired new format and outputs the reformated string in the new_tz_str.
### DateTime Examples
```SQL
SELECT
"2017-Jan-11 15:16:27.467916 UTC" AS "Timestamp 1",
DtFormat(
	'2017-Jan-11 15:16:27.467916 UTC',
	'{0.year:04d}-{0.month:02d}-{0.day:02d} {0.hour:02d}:{0.minute:02d}:{0.second:02d}.{0.microsecond:06d}'
) AS "Timestamp 2",
DtFormatTz(
	'2017-Jan-11 15:16:27.467916 UTC',
	'{0.year:04d}-{0.month:02d}-{0.day:02d} {0.hour:02d}:{0.minute:02d}:{0.second:02d}.{0.microsecond:06d}',
	'UTC',
	'America/Chicago'
) AS "Timestamp 3"
```
Timestamp 1|Timestamp 2|Timestamp 3
--- | --- | ---
2017-Jan-11 15:16:27.467916 UTC|2017-01-11 15:16:27.467916|2017-01-11 09:16:27.467916

## Formatting
### RemoveNewLines(_input_)
Returns text with \n and \r removed.