Publishing data as Linked Data involves data cleaning, mapping and conversion processes from Darwin Core Archives (DwC-A) to RDF triples. The architecture of such a process is shown in the figure and has been structured as described below.

![](https://writelatex.s3.amazonaws.com/kjrqwyrtzbjb/uploads/2037/13748231/1.png)


***
### 1. Data Extraction, Cleaning and Reconciliation Process
The DwC-A are manually extracted from the IPT repository and their occurrences files (occurrence.txt) are processed using [OpenRefine](http://openrefine.org/) tool.  There occurrences are cleaned and converted to standardised data types such as dates, numerical values, etc. and empty columns are removed. OpenRefine also allows adding reconciliation services based on SPARQL endpoints, which return candidate resources from external datasets to be matched to fields in the local datasets.

### 2. RDF Schema Alignment and URI Definition
After cleaning and reconciling, data are converted to RDF triples using [RDF Refine](http://refine.deri.ie/), which is an extension of OpenRefine tool. RDF Refine allows users to go through a graphical interface describing the RDF schema alignment [skeleton](https://github.com/cenpat-gilia/CENPAT-GILIA-LOD/blob/master/Open_refine_scripts/rdf_skelton.json) to be shared among different datasets. The RDF skeleton specifies the subject, predicate and the object of the triples to be generated. The next step in the process is to set up prefixes. Since datasets includes localities, locations and research institutes, we set up prefixes for well-known vocabularies such as the [W3C Basic Geo ontology](https://www.w3.org/2003/01/geo/), [Geonames](http://www.geonames.org/), [DBpedia](http://wiki.dbpedia.org/), [FOAF](http://xmlns.com/foaf/spec/), [Darwin-SW](https://github.com/darwin-sw/dsw) for establishing relationships amongst DwC classes and Taxon Concept. 

In order to generate URI for each resource, in this approach we used GREL (General Refine Expression Language) also provided by OpenRefine, the general structure of the URIs is described below:

`http://[base uri]/[DwC class]/[value]`

where: [base uri] is http://crowd.fi.uncoma.edu.ar:3333/, [DwC class] is the respective DwC class and [value] is the value of the cells in the file of occurrences. It is also important to note that the generated URIs are instances of the classes defined in the DwC standard. Finally, the resulting RDF triple for an occurrence is:

`SUBJECT -> <base_uri/occurrence/f6bbf85d-85ea-4605-87fa-d81aca73a1cd> `

`PREDICATE -> rdf:type` 

`OBJECT -> dwc:Occurrence`


### 3. Publishing and Accessing Data
The transformed biodiversity data have been published, and can to be accessed, through GraphDB which is a highly efficient and robust graph database with RDF and SPARQL support, to access click [here](http://crowd.fi.uncoma.edu.ar:3333/). It allows users to explore the hierarchy of RDF classes [Class hierarchy](http://crowd.fi.uncoma.edu.ar:3333/hierarchy), where each class can be browsed to explore its instances. Similarly, relationships amongst these classes also can be explored giving an overview about how many links exist between instances of the two classes [Class relationship](http://crowd.fi.uncoma.edu.ar:3333/relationships). Each link is a RDF statement where its subject and object are class instances and its predicate is the link itself. Lastly, users also can explore resources providing URIs representing any of the subject, predicate or object of a triple [View resource](http://crowd.fi.uncoma.edu.ar:3333/resource/find). 