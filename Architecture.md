Publishing data as LD involves data cleaning, mapping and conversion processes from DwC-A to RDF triples. The architecture of such a process is shown in the figure and has been structured as described below.

![](https://writelatex.s3.amazonaws.com/kjrqwyrtzbjb/uploads/2037/13748231/1.png)


***
### 1. Data Extraction, Cleaning and Reconciliation Process
The DwC-A are manually extracted from the IPT repository and their occurrences files (occurrence.txt) are processed using OpenRefine tool.  There occurrences are cleaned and converted to standardised data types such as dates, numerical values, etc. and empty columns are removed. OpenRefine also allows adding reconciliation services based on SPARQL endpoints, which return candidate resources from external datasets to be matched to fields in the local datasets.

### 2. RDF Schema Alignment and URI Definition
After cleaning and reconciling, data are converted to RDF triples using RDF Refine, which is an extension of OpenRefine tool. RDF Refine allows users to go through a graphical interface describing the RDF schema alignment [skeleton](https://github.com/cenpat-gilia/CENPAT-GILIA-LOD/blob/master/Open_refine_scripts/rdf_skelton.json) to be shared among different datasets. The RDF skeleton specifies the subject, predicate and the object of the triples to be generated. The next step in the process is to set up prefixes. Since datasets includes localities, locations and research institutes, we set up prefixes for well-known vocabularies such as the W3C Basic Geo ontology, Geonames, DBpedia, FOAF, DarwinSW for establishing relationships amongst DwC classes and Taxon Concept. 

In order to generate URI for each resource, in this approach we used GREL (General Refine Expression Language) also provided by OpenRefine, the general structure of the URIs is described below:

`http://[base uri]/[DwC class]/[value]`

where: [base uri] is the one specifies in Table 1, [DwC class] is the respective DwC class and [value] is the value of the cells in the file of occurrences. It is also important to note that the generated URIs are instances of the classes defined in the DwC standard. Finally, the resulting RDF triple for an occurrence is:

`SUBJECT : <base_uri / occurrence / f6bbf85d -85 ea -4605 -87 fa - d81aca73a1cd >

PREDICATE : rdf : type

OBJECT : dwc : Occurrence`


### 3. Publishing and Accessing Data