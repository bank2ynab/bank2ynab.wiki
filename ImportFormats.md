YNAB documentation: [File Based Importing](https://www.youneedabudget.com/fbi/):

* QFX and OFX (recommended)
* QIF
* CSV (last resort!)

## CSV import

We're going to choose CSV because only some banks might offer QFX or QIF formats while most banks offer CSV either as default or as fallback. So CSV is the most common format that makes sense to support.

## Formats

`bank2ynab` is ready to support a large amount of bank formats. 
[Here is a list of "format" tickets](https://github.com/torbengb/bank2ynab/issues?q=is%3Aissue+is%3Aopen+label%3A%22bank+format%22) we already know about, as well as [these survey results](https://docs.google.com/spreadsheets/d/1KmDkLWEx-aVMlUWpNXafovt6B9GbeDDZ2OruaOp_aqE/edit?usp=sharing).
If you're missing *your* particular format, please [open a new ticket](https://github.com/torbengb/bank2ynab/issues/new) or [fill out this convenient survey form](https://goo.gl/forms/b7SNwTxmQFfnXlMf2)!