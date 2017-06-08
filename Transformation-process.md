Publishing data as Linked Data involves a mapping and conversion process from the data in the DwC-A files to RDF triples. The architecture of such a process is shown in Figure and has been structured as described below:

![Transformation Process](https://writelatex.s3.amazonaws.com/kjrqwyrtzbjb/att/b78c28d5af0b290b5752cace73101534.png)

* First, DwC-A are manually extracted from the IPT repository and thus the files occurrence.txt and eml.xml are processed using OpenRefine tool http://openrefine.org/, where data inside these files are cleaned and converted to standardised data types (dates, numerical values, etc.) and also reconciled using the Encyclopedia of Life (EOL) and DBpedia services. 

* In the second step, data are converted to RDF triples using RDF Refine http://refine.deri.ie/, which is an extension of OpenRefine. Therefore, the tool provides consistent URI schemes meaning that the very same resources will be mapped to the same URIs for each dataset. The complete mapping structure can be seen [here](https://github.com/cenpat-gilia/CENPAT-GILIA-LOD/blob/master/Open_refine_scripts/rdf_skelton.json).

* In the third step RDF triples transformed in the above step are stored in GraphBD platform which contains a SPARQL engine and a reasoner. Developers who want to use public data can use SPARQL queries for accessing the data, without the need of processing the initial files. See [SPARQL Queries page](https://github.com/cenpat-gilia/CENPAT-GILIA-LOD/wiki/SPARQL-Queries) for examples of uses.

