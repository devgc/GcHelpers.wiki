# SQLite Custom Functions

## Filenames
### Basename(_fullname_)
Returns the basename of the fullname
### BasenameN(_fullname,n_)
Returns the basename and parents back N groups
BasenameN('c:\windows\system32\cmd.exe',1) -> 'system32\cmd.exe'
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
## Formatting
### RemoveNewLines(_input_)
Returns text with \n and \r removed.