# We don't know the default filename for your bank

In some cases, we know all about a bank's format _except_ the default filename of the CSV file. When this happens, we still add the format to the configuration but we include a note to users urging them to report the correct default filename. If you're reading this text, then you're one such user -- **thank you for coming here!**

We would like you to submit a new issue and just tell us the name of the format you are using and the default filename of the CSV export as provided by your bank. Please [submit an issue here](https://github.com/torbengb/bank2ynab/issues/new). (You can disregard the issue template.)

You can also add that default filename to your own configuration if you haven't done that already: Replace the value in the line `Source Filename Pattern = ` with the actual default filename you know (without the `.csv` extension).