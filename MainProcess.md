The overall idea is to execute the program without any parameters.

Steps of the program:

1. Parse the configuration file.
1. Find the downloaded CSV files (download path is a config parameter).
1. Use the filename (and the contents?) to determine which conversion format to use (filename pattern is a config parameter).
1. If the format specifies it, run a preprocessing step.
1. Convert the input CSV into a YNAB-readable output CSV (according to format parameters).
1. Optionally delete the input CSV.
1. Perhaps later: automatically upload the output CSV into nYNAB.
1. Repeat from step 2 until no more files match.
1. Display a summary of actions.

#### Testing

* We use [Travis](https://travis-ci.org/torbengb/bank2ynab/branches) for automated testing. Don't break it, keep Travis happy!

#### A note on classes and functions ([source](https://github.com/torbengb/bank2ynab/issues/55#issuecomment-340228391))

We have:

* __Bank2Ynab__ which is basically the main application, taking care of user interaction, retrieving parameters and setting up things;
* __B2YBank__ class of objects that basically represent each section of the configuration and take care of parsing and writing data

* So in practice we have a Bank2Ynab object creating and holding a collection of B2YBank objects (one for each bank), and telling them to do work.
* This means that parsing and writing can now be tested in isolation. 
* It also means that one can now subclass B2YBank to implement custom parsing logic, and the application should be able to pick up these custom classes and treat them like the default one.
* The reading function `clean_data()` logically mirrors `write_data`. 
* The methods starting with underscore are supposed to be internal, so subclasses should only care about `get_files`, `read_data` and `write_data`.

