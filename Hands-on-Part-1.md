[[Home]]

### Triplestore

Download sample RDF data from [here]().

Launch Fuseki (SPARQL Endpoint).

    $ cd oracle-support/fuseki
    $ ./fuseki-server --config config-oracle.ttl --port 3030

Upload RDF data to the triplestore.

* Open web browser and go to http://localhost:3030.
* add data > select files.. (select the RDF file downloaded)
* upload now

Go to query tab and try the following queries.

    SELECT ?subject ?predicate ?object
    WHERE {
      <http://openflights.org/resource/route/id/35827> ?predicate ?object
    }
    LIMIT 25

### Inference Rules

Create a rulebase (a set of inference rules).

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > Rulebases
* Right click > Create Rulebase...
    * Rulebase name: openflights

Create a rule.

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > Rulebases > OPENFLIGHTS
* Right click > Add Rule...
    * Rule name: has_flilght_to
    * Antecedents: (?r rdf:type :Route)(?r :source_airport ?s)(?r :destination_airport ?d)
    * Filter: -
    * Consequents: (?s :has_flight_to ?d)
    * Base Alias: http://openflights.org/

Create an entailment.

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > Entailments
* Right click > Create Entailment...
    * Models tab: TEST_MODEL (search and double click)
    * Rulebases tab: OPENFLIGHTS (search and double click)
    * Apply

Include the entailment into search scope.

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > Models > TEST_MODEL
* Right click > Open
* Click the search icon for Rulebases
    * Include OPENFLIGHTS > OK

Search for the triples generated.

    SELECT ?s ?o 
    WHERE 
      { ?s <http://openflights.org/has_flight_to> ?o } 
    LIMIT 1000

### R2RML

[R2RML](https://www.w3.org/TR/r2rml/) is a W3C standard to define mappings to generate RDF data from table format data in relational databases.

![screen shot 2018-11-22 at 18 19 39](https://user-images.githubusercontent.com/4862919/48893228-34471400-ee83-11e8-8ba3-b687fb8a2df0.jpg)

Check original data in table format.

* Open SQL Developer
* Connections > rdfuser > Tables
* Click the following table names and see Data tab
    * AIRLINES
    * AIRPORTS
    * PLANES: Note that this table does not have ID column but IATA is actual id
    * ROUTES: Note that the values of EQUIPMENT column are space separated codes

### RDF View

When the data source is managed by relational database, it is common to generate RDF data from table data and **store it again into triplestore** to build SPARQL endpoint. On the other hand, using RDF View function, SPARQL queries are converted into SQL(s) and **executed on relational database**, so that we don't need to maintain two duplicated datasets (table format dataset and RDF dataset).

![screen shot 2018-11-22 at 18 13 49](https://user-images.githubusercontent.com/4862919/48892965-95bab300-ee82-11e8-9bd3-06df0ee00eb1.jpg)