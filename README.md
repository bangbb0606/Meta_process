## WOS / PubMed Literature Data Extraction Tool

This tool consists of two separate Python scripts, which are used to parse the plain text files exported from Web of Science (WOS) and PubMed, and extract the key fields of each literature record and save them into an Excel workbook (one worksheet is created for each input .txt file).

### Environmental dependence
>Python 3.10 or higher
##### Make sure the following Python libraries have been installed:
```pip install pandas openpyxl```
>Openpyxl is used for writing Excel files, while pandas is used for data processing and exporting DataFrames.


## Permission
This tool is intended solely for research and learning purposes. Please abide by the data usage terms of Web of Science and PubMed.
