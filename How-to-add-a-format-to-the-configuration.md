There are two ways to add a new bank format, depending on how involved you want to be in the process.

1. Write the configuration yourself
2. Submit a response to our [bank format survey](https://goo.gl/forms/b7SNwTxmQFfnXlMf2)


## Understanding the default configuration

The default configuration parameters are listed in the codeblock below. These are the defaults that every bank will have set. Thankfully, you only need to modify those that are different for your bank. 

For example, if your bank uses different input columns but everything else remains the same, you only need to have one line in your bank's configuration which changes the input columns. All other parameters will retain the default values.

The main parameters that differ from bank to bank are the Source Filename Pattern and the Input Columns. Input Columns are explained in the next section.

```
# Specify where you save your downloaded CSV files - if this fails it will try to find your Downloads directory
Source Path = c:\users\example-username\Downloads
# Direct bank download - not currently implemented in any way!
Bank Download = False
Bank Download URL =
Bank Download Login =
Bank Download Auth1 =
Bank Download Auth2 =
# Filename search - searches for files beginning with the "Source Filename Pattern". Can use a Regex.
Source Filename Pattern = example_transaction_export_filename
Source Filename Extension = .csv
Use Regex for Filename = False
# Source file formatting
Source CSV Delimiter = ,
Header Rows = 1
Footer Rows = 0
Input Columns = Date,Payee,Outflow,Inflow,Running Balance
# (see https://docs.python.org/2/library/datetime.html#id1 for date format strings)
Date Format = 
Inflow or Outflow Indicator =
# Output file formatting
Output Columns = Date,Payee,Category,Memo,Outflow,Inflow
Output Filename Prefix = fixed_
# Post-processing
Delete Source File = True
# Plugins
Plugin =
```

### Input Columns

YNAB looks for an input format that contains the following columns: Date, Payee, Category, Memo, Outflow, Inflow. Bank2YNAB uses these labels when parsing a transaction file. Any label in the "Input Columns" that does not match one of these labels is simply ignored. For legibility, we commonly use "skip" in the place of any column that we do not want to include. Take the below sample data as an example.

`Transaction Date, Receiving Account, Transaction ID Code, Ingoing, Outgoing, Running Balance`

We don't want the ID code or the Running Balance, so our config for this bank would be:

`Date,Payee,skip,Inflow,Outflow,skip`

You'll notice that we haven't referenced two of the YNAB categories here - Category and Memo. It's not good practice to take the bank's own categories, if available, as they won't match your YNAB categories and may cause confusion. The Memo field, if left blank, will automatically be filled in with the Payee data. 

Some banks don't split Inflow and Outflow and just use negative amounts to indicate Outflow - negative Inflows are automatically processed as Outflows by YNAB, so just refer to it as Inflow.

Some banks take this a step further and indicate whether an amount is an Inflow or Outflow from another column. In this case, use the "Inflow or Outflow Indicator". This takes 3 parameters - the indicator column (index starting from zero), inflow indicator, and outflow indicator, e.g.

`Inflow or Outflow Indicator = 12,C,D`

Mark the columns with the positive amounts as `Inflow` and the column with the flag as `CDFlag` in the `Input Columns` config parameter.

### Source File Formatting

"Source CSV Delimiter" refers to the character used to separate values in the CSV file. Usually this is a comma, but occasionally a semicolon or other character is used. 

If the bank file has superfluous rows at the start and end of the file, these can be skipped by setting the "Header Rows" and "Footer Rows" parameters.

### Date Format

YNAB handles dates pretty well on its own, but it's good practice to provide your bank's date format just in case, e.g. Date Format = %d/%m/%Y
(see [https://docs.python.org/2/library/datetime.html#id1](https://docs.python.org/2/library/datetime.html#id1) for date format strings)
```
# DATE FORMATS:
# %y   2-digit year
# %Y   4-digit year
# %m   2-digit month number
# %b   3-char month name
# %B   full month name
# %d   2-digit day of the month
# %H   2-digit hour (24h)
# %M   2-digit minutes
# %S   2-digit seconds
# .-/:  Specify delimiter as provided in the input
```

### Plugins

Some banks will require pre-processing to convert to a usable format, e.g. banks using HTML format. There is a plugin system that can be used to process these. The "Plugin" parameter is used to refer to the plugin used. The plugin system is explained in more detail in its [documentation (linked here)](https://github.com/torbengb/bank2ynab/wiki/WorkingWithPlugins).