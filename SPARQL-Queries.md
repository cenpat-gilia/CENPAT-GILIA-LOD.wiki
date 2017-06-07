This page aims to show how the different types of observations of species can be retrieved, complemented with information of another datasets and filtered by submitting SPARQL queries to the endpoint http://crowd.fi.uncoma.edu.ar:3333/sparql.

### 1- Number of species observations per country.

```ruby
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX geo-ont: <http://www.geonames.org/ontology#>

SELECT  ?country (COUNT(?s) as ?count)  
{ 
    ?s a dc:Location.
    ?s geo-ont:countryCode ?country.   
}
GROUP BY ?country

```
### 2- Number of observed species grouped by scientific name.

```ruby

PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>

SELECT ?scname (COUNT(?s) AS ?observations)   
{ 
    ?s a dwc:Occurrence.
    ?s dsw:toTaxon ?taxon.
    ?taxon dwc:scientificName ?scname
}
GROUP BY ?scname

```

### 3- Conservation status of species.

```ruby

PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>

SELECT ?resumen ?c_status ?c_status_system
WHERE {
    ?s a dwc:Taxon.
    ?s owl:sameAs ?resource .     
SERVICE <http://dbpedia.org/sparql> { 
    ?resource dbo:abstract ?resumen . 
    ?resource dbo:conservationStatus ?c_status.
    ?resource dbo:conservationStatusSystem ?c_status_system.
        
    FILTER (LANG(?resumen)="en")} 
}

```
### 4- Obtain species identifiers in taxonomic databases..

```ruby

PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>

SELECT ?scientific_name ?itis_id ?worms_id ?gbif_id ?eol_id
WHERE
{
 ?s a dwc:Taxon.
 ?s owl:sameAs ?resource .
 SERVICE <http://dbpedia.org/sparql> {
 	?resource owl:sameAs ?wikidata_link.
 	FILTER regex(STR(?wikidata_link),
 	"http://www.wikidata.org/entity/", "i")     
 }
 SERVICE <http://query.wikidata.org/sparql> {
 	?wikidata_link rdfs:label ?scientific_name.
 	?wikidata_link wdt:P815 ?itis_id.
 	?wikidata_link wdt:P850 ?worms_id.
 	?wikidata_link wdt:P846 ?gbif_id.
 	?wikidata_link wdt:P830 ?eol_id.
 	FILTER(LANG(?scientific_name) = "en")
 }
}






