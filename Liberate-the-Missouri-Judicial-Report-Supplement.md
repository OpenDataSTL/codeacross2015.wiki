Head to [Missouri Judicial Report Supplement: Fiscal Year 2014](http://www.courts.mo.gov/page.jsp?id=83286)  
Pick a table. 
Convert the table to CSV.  
Upload it to the [data project page](https://github.com/OpenDataSTL/stl-datasets/tree/master/JudicialReportsFY14) with a pull request.  
  
Or do data checks. Pick an uploaded table, and check it over for conversion errors or missing data.  
We also need metadata for uploaded tables. Do this as a Markdown file, e.g. ```Table095-municipal-warrants.md``` is the metadata for Table 95.  
Following the naming convention of ```Table###-lowercase-stub-name.csv``` for your output.  
Following the naming convention of ```Table###-lowercase-stub-name.md``` for your metadata.  

*Here is the basic procedure I used for converting the table*  
* Copy all text from the PDF and paste into Notepad++
* Stripped out header information and footers
* Removed all dashes and replaced with triple dashes (planning to use dash to separate words).
* Converted all consecutive words to stub style
  * Used Find-Replace with Regular expression
  * Find ([A-Za-z]+\.*) ([A-Za-z\.]+) 
  * Replace \1-\2
* Removed all commas
* Did some table specific adjustments to line up some column weirdness (mostly with RegExp Find-Replace)
* Converted spaces between words and note characters to dashes.
* Converted all spaces to commas (should be separating columns only).
* Paste into Excel. Convert from comma delimited text to data
* Converted dashes to spaces.
* Converted triple spaces to single dash
* Fix column alignment