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