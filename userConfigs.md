The **new version** of `bank2ynab` contains 2 configuration files:
1. `user_configuration.conf`
   * Use this file to specify your own path to the downloaded bank statements.
   * You can also override other settings, e.g. whether or not to delete the source file after conversion.
   * This is where you [add your YNAP API access token](https://github.com/bank2ynab/bank2ynab/wiki/Create-your-YNAB-API-access-token).
1. `bank2ynab.conf`
   * This file is not meant to be edited by the user. It contains program default settings, and most importantly the specification for each individual banking format.

***

The **initial release** includes just one configuration file. This contains:

* user default parameters (e.g. path to user's download directory)
* program default parameters
* conversion rules for all input CSV formats