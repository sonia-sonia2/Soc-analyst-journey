# SPL Queries - Basic to Advanced

## Basic
- index=*
- index=_internal
- index=* | stats count
- index=* | stats count by sourcetype

## Intermediate  
- index=_internal log_level=ERROR
- index=_internal | top limit=5 sourcetype
- index=_internal | timechart count by log_level

## Advanced
- index=_internal | rare limit=5 sourcetype
- index=* EventCode=4625 | stats count by Account_Name | where count > 5
