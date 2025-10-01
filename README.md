This repository contains my script to merge three clinical inventories (containing >13,000 specimens) and clean up formatting for single file upload into the OpenSpecimen tracking database.

**This script is for demonstration purposes only, Access to the real patient inventory is restricted**

## Packages
- pandas
- numpy

## Changes
- 3 csv files merged into single csv file
- Empty rows for two columns filled with the proper input according to OpenSpecimen required formatting.
- Ensured no duplicate barcodes exist- each barcode should be a unique specimen
- Two classifications for "Pathology Status" column changed in accordance to OpenSpecimen required text.
- Counts for each anatomic site displayed
