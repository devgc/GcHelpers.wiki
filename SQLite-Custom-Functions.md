# SQLite Custom Functions

## Filenames
### Basename(_fullname_)
Returns the basename of the fullname
### BasenameGroup(_fullname,n_)
Returns the basename and parents back N groups
BasenameGroup('c:\windows\system32\cmd.exe',1) -> 'system32\cmd.exe'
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
## Formatting
### RemoveNewLines(_input_)
Returns text with \n and \r removed.