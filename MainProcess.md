## What should the process actually do?

Here's a suggestion - it might give you ideas on how to improve it:

* user executes the script
  * optionally provides [[CLI parameters]]
  * if CLI parameters are absent, values are fetched from user config
  * if user configs are absent, default values are used
* download from bank (if specified in user config; default no)
  * (magic happens?)
* convert to YNAB format (if specified in user config; default yes)
  * search in download path for all files that match pattern
  * for each match, convert file to YNAB format
  * remove downloaded file (if specified in user config; default yes)