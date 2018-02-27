Dates appear in two places:
* Dates in file names
* Dates in data rows

## Dates in file names

Dates in file names are parsed using regex. There is a comment block with useful samples. We hope this makes it less daunting:
```
# FILENAME REGEX DATE FORMATS:
# YYYY       ([12][0-9]{3})
# mm         (0[1-9]|1[0-2])
# dd         (0[1-9]|[12]\d|3[01])
# YYYYmmdd   (([12][0-9]{3})(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01]))
# YYYY-mm-dd (([12][0-9]{3})-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01]))
# HH         (0[1-9]|1[0-9]|2[0-3])
# MM         ([0-5][0-9])
# SS         ([0-5][0-9])
# HHMMSS     ((0[1-9]|1[0-9]|2[0-3])([0-5][0-9])([0-5][0-9]))
# HH:MM:SS   ((0[1-9]|1[0-9]|2[0-3]):([0-5][0-9]):([0-5][0-9]))
```

[Here is a regex sandbox](https://regex101.com/r/fOr9st/5) where we can test variations of the above. 

## Dates in data rows

Dates in data rows are parsed using `%%` patterns. It's important to note that there must be two `%` for it to work.
```
# DATE COLUMN FORMATS:
# %%y   2-digit year
# %%Y   4-digit year
# %%m   2-digit month
# %%d   2-digit day
# %%H   2-digit hour (24h)
# %%M   2-digit minutes
# %%S   2-digit seconds
# .-/:  Specify delimiter as provided in the input
```
