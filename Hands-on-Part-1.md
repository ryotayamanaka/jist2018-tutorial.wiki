[[Home]] >

## Overview

The typical workflow to build SPARQL endpoint from existing table format 
datasets is as below.

    Table Data
     |                1. R2RML mapping
    RDF Data
     |                2. load (or use RDF View)
    Triplestore
     |                3. run inference rules
    Enriched Dataset
     |                4. deploy
    SPARQL Endpoint

In this tutorial, the key concepts are explained in the following order.

* How to use Endpoint with existing RDF data
  * [SPARQL Endpoint](#sparql-endpoint)
  * [Inference rules](#inference_rules)

* How to generate RDF data from table data
  * [Table Data](#table-data)
  * [R2RML Mapping](#r2rml-mapping)
  * [RDF View](#rdf-view)

## SPARQL Endpoint

Download a sample RDF data file from [here](http://icgc.link/repository/others/openflights.nt.zip).
This dataset is about airports and airline routes between the airports,
and its original data (csv format) is available from [openflights.org](https://openflights.org/data.html)
under Open Data License ([details](https://openflights.org/data.html#license)).

The data schema is like the drawing below.

![screen shot 2018-11-26 at 01 51 51](https://user-images.githubusercontent.com/4862919/48981842-e437ae00-f11d-11e8-957b-dd4813f03b40.jpg)

Let's upload this RDF data to the triplestore via its endpoint.

* Open web browser and go to http://<ip_address>:3030.
* add data > select files.. (select the RDF file downloaded)
* upload now

Go to "query" tab and try the following queries.

    PREFIX  rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX   of: <http://openflights.org/>

    SELECT ?a ?sa ?da ?e
    WHERE {
      ?r rdf:type of:Route
    . ?r of:airline [ rdfs:label ?a ; of:country "Japan" ]
    . ?r of:source_airport [ of:city "Osaka" ; rdfs:label ?sa ]
    . ?r of:destination_airport [ rdfs:label ?da ]
    . ?r of:primary_equipment [ rdfs:label ?e ]
    }
    LIMIT 1000

To connect directly to the database behind the SPARQL endpoint,
we can use SQL clients such as SQL Developer.

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > Models > Regular Models > TEST_MODEL
* Right click > Open

Run the same query.

![screen shot 2018-11-26 at 04 00 19](https://user-images.githubusercontent.com/4862919/48983254-d12dd980-f12f-11e8-8ed1-30c0a1cbf3d6.jpg)

## Inference Rules

![screen shot 2018-11-25 at 21 19 26](https://user-images.githubusercontent.com/4862919/48978963-71b3d780-f0f7-11e8-830d-964e0037d896.jpg)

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

![screen shot 2018-11-26 at 04 04 47](https://user-images.githubusercontent.com/4862919/48983307-7d6fc000-f130-11e8-824c-8241ad4aeacc.jpg)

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

![screen shot 2018-11-26 at 04 07 44](https://user-images.githubusercontent.com/4862919/48983340-de979380-f130-11e8-9d66-aefaaacfaa01.jpg)

Search for the triples generated.

    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX   of: <http://openflights.org/>

    SELECT ?sa ?p ?da
    WHERE {
      ?s ?p ?d
    . ?s of:has_flight_to ?d
    . ?s rdfs:label ?sa
    . ?d rdfs:label ?da
    }
    LIMIT 1000

Using the new predicate, we can find the relationship between source airports and destination airport without route resources, but we can't retrieve the information associated to route resources (airline, equipment, etc.) in this case.

    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX   of: <http://openflights.org/>

    SELECT ?sa ?da
    WHERE {
      ?s of:has_flight_to ?d
    . ?s of:city "Osaka" ; rdfs:label ?sa
    . ?d rdfs:label ?da
    }
    LIMIT 1000

## Table Data

Download the datasets (4 files) from [here](https://openflights.org/data.html) and put them into `/input` directory.

    $ cd ~/jist2018-tutorial
    $ ls input/
    airlines.dat  airports.dat  planes.dat  routes.dat

Create tables.

    $ docker exec oracle sqlplus rdfuser/rdfuser@orclpdb1 \
      @/opt/jist2018-tutorial/scripts/load/create_tables.sql

Load data into the tables.

    $ docker exec oracle sqlldr rdfuser/rdfuser@orclpdb1 \
      /opt/jist2018-tutorial/scripts/load/airports.ctl \
      /opt/jist2018-tutorial/log/airports.log
    $ docker exec oracle sqlldr rdfuser/rdfuser@orclpdb1 \
      /opt/jist2018-tutorial/scripts/load/airlines.ctl \
      /opt/jist2018-tutorial/log/airlines.log
    $ docker exec oracle sqlldr rdfuser/rdfuser@orclpdb1 \
      /opt/jist2018-tutorial/scripts/load/routes.ctl \
      /opt/jist2018-tutorial/log/routes.log
    $ docker exec oracle sqlldr rdfuser/rdfuser@orclpdb1 \
      /opt/jist2018-tutorial/scripts/load/planes.ctl \
      /opt/jist2018-tutorial/log/planes.log

## R2RML Mapping

[R2RML](https://www.w3.org/TR/r2rml/) is a W3C standard language to define mappings for creating RDF views against table format data particularly in relational databases.

![screen shot 2018-11-22 at 18 19 39](https://user-images.githubusercontent.com/4862919/48893228-34471400-ee83-11e8-8ba3-b687fb8a2df0.jpg)

Here, the dataset is already loaded into Oracle database as normal tables. Let's check the tables.

* Open SQL Developer
* Connections > rdfuser > Tables
* Click the following table names and see Data tab
    * AIRLINES
    * AIRPORTS
    * PLANES (Note: this table does not have ID column but IATA is actual ID)
    * ROUTES (Note: EQUIPMENT column has space-separated multiple values)

![screen shot 2018-11-25 at 21 10 16](https://user-images.githubusercontent.com/4862919/48978891-4a103f80-f0f6-11e8-9ab9-ac75805d4115.jpg)

The sample of R2RML mapping is here: [r2rml.ttl](https://github.com/ryotayamanaka/jist2018-tutorial/blob/master/scripts/r2rml/r2rml.ttl)

For defining Airline type resources, "airlines" table is referred.

    <#Airline>
      rr:logicalTable [ rr:tableName "airlines" ] ;

The URI of the subject is like below. rr:class also generates triples with rdf:type predicate.

      rr:subjectMap [
        rr:template "http://openflights.org/Airline/{airline_id}" ;
        rr:class of:Airline ;
      ] ;

    e.g.
    <http://openflights.org/Airport/2334> rdf:type <http://openflights.org/Airport>

Using "name" column value, triples with rdfs:label are also generated. Other data properties are also defined as well.

      rr:predicateObjectMap [
        rr:predicate rdfs:label ;
        rr:objectMap [ rr:column "name" ] ;
      ] ;

    e.g.
    <http://openflights.org/Airport/2334> rdfs:label "Osaka International Airport"

For Route resources, a view RouteView is defined to add PRIMARY_EQUIPMENT column.

    <#Route>
      rr:logicalTable <#RouteView> ;

The first equipment value (3 letters code) is assumed to be a primary equipment here.

    <#RouteView>
      rr:sqlQuery """
        SELECT
          routes.*
        , SUBSTR(equipment, 1, 3) primary_equipment
        FROM routes
      """ .

Here, route table and airline table are joined with airline_id columns, and an object property is defined.

      rr:predicateObjectMap [
        rr:predicate of:airline ;
        rr:objectMap [
          rr:parentTriplesMap <#Airline> ;
          rr:joinCondition [ rr:child "airline_id"; rr:parent "airline_id" ]
        ]
      ] ;

    e.g.
    <http://openflights.org/Route/2B_MRV_ASF> of:airline <http://openflights.org/Airline/410>

## RDF View

When the data source is managed by relational database, it is common to generate RDF data from table data and **store it again into triplestore** to build SPARQL endpoint. On the other hand, using RDF View function, SPARQL queries are converted into SQL(s) and **executed on relational database**, so that we don't need to maintain two duplicated datasets (table format dataset and RDF dataset).

![screen shot 2018-11-22 at 18 13 49](https://user-images.githubusercontent.com/4862919/48892965-95bab300-ee82-11e8-9bd3-06df0ee00eb1.jpg)

Create a RDF View with the R2RML mapping above.

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > RDF Views
* Right click > R2RML Editor...
* Directory icon > Choose R2RML mapping file ([r2rml.nt](https://raw.githubusercontent.com/ryotayamanaka/jist2018-tutorial/master/scripts/r2rml/r2rml.nt))
* Enter view name as "openflights" > Click "Commit Mapping To"
* Yes, for confirming to create a view.

![screen shot 2018-11-26 at 04 16 05](https://user-images.githubusercontent.com/4862919/48983442-2965db00-f132-11e8-958d-200214c361e1.jpg)

Issue SPARQL queries against the RDF View.

* Open SQL Developer
* Connections > rdfuser > RDF Semantic Graph > RDF Views > OPENFLIGHTS
* Right click > Open

Try the same SPARQL query as before.

    PREFIX  rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX   of: <http://openflights.org/>

    SELECT ?a ?sa ?da ?e
    WHERE {
      ?r rdf:type of:Route
    . ?r of:airline [ rdfs:label ?a ]
    . ?r of:source_airport [ of:city "Osaka" ; rdfs:label ?sa ]
    . ?r of:destination_airport [ rdfs:label ?da ]
    . ?r of:primary_equipment [ rdfs:label ?e ]
    }
    LIMIT 1000

This SPARQL query is converted to SQL(s) and executed against relational tables.

## Change Logs

* 2018-12-23: Included the sample RDF file into this repository and specified its license.
* 2019-05-01: Added "Table Data" section to describe how to load the CSV data to database.