# Add a table  
Head to [Missouri Judicial Report Supplement: Fiscal Year 2014](http://www.courts.mo.gov/page.jsp?id=83286)  
Pick a table. 
Convert the table to CSV.  
Upload it to the [data project page](https://github.com/OpenDataSTL/stl-datasets/tree/master/JudicialReportsFY14) with a pull request.  
Following the naming convention of ```Table###-lowercase-stub-name.csv``` for your output, e.g. ```Table095-municipal-warrants.csv```.  
  
# Or do a data check  
Pick an uploaded table, and check it over for conversion errors or missing data.  
  
# Or add metadata  
We also need metadata for uploaded tables. Do this as a Markdown file, e.g. [Table095-municipal-warrants.md](https://github.com/OpenDataSTL/stl-datasets/blob/master/JudicialReportsFY14/Table095-municipal-warrants.md) is the metadata for Table 95.  
Following the naming convention of ```Table###-lowercase-stub-name.md``` for your metadata.  
Table Number = the assigned Table number as an integer (no zero-padding).  
Category = The all-caps category listed on the [report page](http://www.courts.mo.gov/page.jsp?id=83286). This could be the same for multiple tables and should be in the original PDF name. Change from ALL CAPS to Title Case.  
Category Description = The description of the category from the [report page](http://www.courts.mo.gov/page.jsp?id=83286).  
Title = The title of the table. Should be third line of first header, after Table Number and Source.  
Source = The source of the table. Should be second line of first header, after Table Number and before Source.  
    
# Important notes  
Convert special character footnotes to numbered footnotes. See the [Table 95 metadata](https://github.com/OpenDataSTL/stl-datasets/blob/master/JudicialReportsFY14/Table095-municipal-warrants.md) for an example.  
  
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
  
*Possible software - Some cost $$$ but may have trials*  
* Notepad++ (for RegEx)  
* Excel (formulas to fill nulls)  
* [Datawatch Monarch](http://www.datawatch.com/products/monarch/) (Able to do structured PDF extraction)?  
* [FME](http://www.safe.com) (CSV to CSV attribute transformation)  
* Python (CSV read/write and ```re``` for RegEx)  
