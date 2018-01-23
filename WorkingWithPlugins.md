## Why? When to use a plugin?

Plugins are only necessary in those cases when the YNAB conversion is more than just rearranging the CSV columns. Typical use cases are files that use special date formats, and files that use a credit/debit flag in one column to indicate whether the transaction amount is an Inflow or Outflow. 

## How?

1. To create a new plugin, it's usually best to copy the contents of an existing plugin and use that as a template, because the differences will be relatively small. 
1. Use "replace all" to rename "YourActualBank" into a descriptive name for the actual bank this plugin is for. (There are 4 occurrences.)
1. For all of the below, note that Python starts counting at zero. So the first column in a row would be referenced as `[0]`, not `[1]`!
1. Besides creating this plugin, you also need to reference it in `bank2ynab.conf` by adding the line `Plugin = YourActualBank` in the section about this bank.


### Sections you need to change

YNAB expects these columns in this order: `Date,Payee,Category,Memo,Outflow,Inflow` so the plugin must generate these columns. 

In the following examples, it is assumed that *column 9* contains the relevant source data. Note that your plugin should only read each source column once. (The plugin *can* put the same source column into more than one target column, but it would typically not make sense to do so.)

Each example must be written on a line by itself, and make sure to preserve the indentation!

1. `DATE STUFF`: YNAB's date format is "DD/MM/YYYY".  
If your CSV has this, then you only need to specify: `tmp["Date"] = row[9]` where `9` is the column number in the input file.  
If your file uses a different date format, then you need two lines. First read the date into a variable using `date = row[9]` and then build the actual date using substrings, for instance when source format is "DD-MM-YYYY" with delimiters: `tmp["Date"] = date[0:1] + '/' + date[3:4] + '/' + date[6:9]` (remember that Python counts from zero!) See [[date formatting|DateFormatting]] for details.
1. PAYEE STUFF: Specify: `tmp["Payee"] = row[9]` where `9` is the column number in the input file.
1. CATEGORY STUFF: Specify: `tmp["Category"] = row[9]` where `9` is the column number in the input file.
1. MEMO STUFF: Specify: `tmp["Memo"] = row[9]` where `9` is the column number in the input file.
1. AMOUNT STUFF:  
YNAB accepts positive values in `Inflow` and `Outflow` and treats them as they are: `tmp["Inflow"] = row[9]` and `tmp["Outflow"] = row[9]` where `9` is the column number in the input file.  
If the input file only has one amount column that uses negative values for outflows, then we can map that too: `tmp["Inflow"] = row[9]` and `tmp["Outflow"] = ''` where `9` is the column number in the input file.  
If there is only one amount column, and another column uses a value to indicate whether the amount is an inflow or an outflow, then use an `if/else` block: 

        # C means inflow (credit), D means outflow (debit)
                        if row[10] == 'C':
                            tmp["Outflow"] = ''
                            tmp["Inflow"] = row[9]
                        else:
                            tmp["Outflow"] = row[9]
                            tmp["Inflow"] = ''

