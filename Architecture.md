Publishing data as LD involves data cleaning, mapping and conversion processes from DwC-A to RDF triples. The architecture of such a process is shown in the figure and has been structured as described below.

![](https://writelatex.s3.amazonaws.com/kjrqwyrtzbjb/uploads/2037/13748231/1.png)


***
### 1. Data Extraction, Cleaning and Reconciliation Process
The DwC-A are manually extracted from the IPT repository and their occurrences files (occurrence.txt) are processed using OpenRefine tool.  There occurrences are cleaned and converted to standardised data types such as dates, numerical values, etc. and empty columns are removed. OpenRefine also allows adding reconciliation services based on SPARQL endpoints, which return candidate resources from external datasets to be matched to fields in the local datasets.

### 2. RDF Schema Alignment and URI Definition

### 3. Publishing and Accessing Data