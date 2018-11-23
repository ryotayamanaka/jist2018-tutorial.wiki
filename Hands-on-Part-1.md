[[Home]]

### Triplestore

Download sample RDF data from [here]().

Launch Fuseki (SPARQL Endpoint).

    $ cd oracle-support/fuseki
    $ ./fuseki-server --config config-oracle.ttl --port 3030

Open web browser and go to http://localhost:3030.

Click **add data**, then **select files..** to select the RDF file (.ttl) downloaded. Click **upload now** to upload the file.

Go to query tab and try the following queries.

```
SELECT ?subject ?predicate ?object
WHERE {
  <http://openflights.org/resource/route/id/35827> ?predicate ?object
}
LIMIT 25
```

### Inference Rules

Create a rulebase (a set of inference rules).

* Go to SQL Developer
* Connections > RDF Semantic Graph > Rulebases
* Right click > Create Rulebase...
    * Rulebase name: openflights

Create a rule.

* Go to SQL Developer
* Connections > RDF Semantic Graph > Rulebases > OPENFLIGHTS
* Right click > Add Rule...
    * Rule name: has_flilght_to
    * Antecedents: 
    * Filter:
    * Consequents:
    * Base Alias: 

Create an entailment.





### R2RML

[R2RML](https://www.w3.org/TR/r2rml/) is a W3C standard to define mappings to generate RDF data from table format data in relational databases.

![screen shot 2018-11-22 at 18 19 39](https://user-images.githubusercontent.com/4862919/48893228-34471400-ee83-11e8-8ba3-b687fb8a2df0.jpg)

### RDF View

When the data source is managed by relational database, it is common to generate RDF data from table data and **store it again into triplestore** to build SPARQL endpoint. On the other hand, using RDF View function, SPARQL queries are converted into SQL(s) and **executed on relational database**, so that we don't need to maintain two duplicated datasets (table format dataset and RDF dataset).

![screen shot 2018-11-22 at 18 13 49](https://user-images.githubusercontent.com/4862919/48892965-95bab300-ee82-11e8-9bd3-06df0ee00eb1.jpg)