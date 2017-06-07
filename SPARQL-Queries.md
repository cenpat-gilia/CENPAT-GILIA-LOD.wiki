This page aims to show how the different types of observations of species can be retrieved, complemented with information of another datasets and filtered by submitting SPARQL queries to the endpoint http://crowd.fi.uncoma.edu.ar:3333/sparql.

### 1- Number of species observations per country.

```ruby
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX geo-pos: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo-ont: <http://www.geonames.org/ontology#>
SELECT  ?country (COUNT(?s) as ?count)  
{ 
    ?s a dc:Location.
    ?s geo-ont:countryCode ?country.   
}
GROUP BY ?country

```
### 1- Number of observed species grouped by scientific name.

```ruby
PREFIX dc: <http://purl.org/dc/terms/>
PREFIX geo-pos: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo-ont: <http://www.geonames.org/ontology#>
PREFIX dwc: <http://rs.tdwg.org/dwc/terms/>
PREFIX dsw: <http://purl.org/dsw/>
SELECT ?scname (COUNT(?s) AS ?observations)   
{ 
    ?s a dwc:Occurrence.
    ?s dsw:toTaxon ?taxon.
    ?taxon dwc:scientificName ?scname
}
GROUP BY ?scname

```
