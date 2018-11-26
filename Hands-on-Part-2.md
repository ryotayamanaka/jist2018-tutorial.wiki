[[Home]] >

Databases storing property graph model data is known as "graph databases", one of no-sql database management systems.

* [Triplestores & Graph Databases](https://docs.google.com/presentation/d/1FydWibVTeGOBdKB036EUIM9FgJkw2nrCOJ0JXuJbs5E/edit#slide=id.g3df7f73246_0_76)
* [An overview of Graph database query languages](https://developer.ibm.com/dwblog/2017/overview-graph-database-query-languages/)
* [The GQL Manifesto](https://gql.today/)
* [Graph Queries and Algorithms e.g. Oracle Labs PGX](https://github.com/ryotayamanaka/pgx-training/blob/master/slides/oracle-labs-pgx_20180808_image.pdf)

## Property Graph

In property graph model, each node and edge can have a list of key-value pairs.

![screen shot 2018-11-25 at 15 28 59](https://user-images.githubusercontent.com/4862919/48976225-e4588f00-f0c6-11e8-8380-67855f544161.jpg)

The RDF dataset generated in Part 1 can be converted to the following property graph for example.

![screen shot 2018-11-25 at 21 22 40](https://user-images.githubusercontent.com/4862919/48979029-45e52180-f0f8-11e8-86b1-a1bf6b8585e3.jpg)



## Possible Mapping Method

**No standard Table-PG mapping yet!**

[G2GML](https://github.com/g2gml/about/wiki) is a method to define mapping from RDF graph to property graph.

`openflights.g2g`

    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX of: <http://openflights.org/>

    (a:airport {name:l, iata:i, city:c})
        ?a rdf:type of:Airport .
        ?a rdfs:label ?l .
        ?a of:iata ?i .
        ?a of:city ?c .

    (a1:airport)-[:has_flight_to {airline:al, country:c, plane:p}]->(a2:airport)
        ?r of:source_airport ?a1 .
        ?r of:destination_airport ?a2 .
        ?r of:airline [ rdfs:label ?al ; of:country ?c ] .
        ?r of:primary_equipment [ rdfs:label ?p ] .

Using the mapping above, create property graph format data.

    $ cd ~/work/jist2018-tutorial
    $ g2g scripts/g2gml/openflights.g2g output/openflights.nt -o output/openflights

`openflights.pg`

    "http://openflights.org/Airport/1926"	:airport	name:"Owen Roberts International Airport"	iata:GCM	city:Georgetown
    "http://openflights.org/Airport/18"	:airport	name:"Reykjavik Airport"	iata:RKV	city:Reykjavik
    "http://openflights.org/Airport/9889"	:airport	name:"Melangguane Airport"	iata:MNA	city:Melonguane
    ..
    "http://openflights.org/Airport/3395"   "http://openflights.org/Airport/3392"   :has_flight_to  airline:"Shenzhen Airlines"     country:China   plane:"Airbus A319"
    "http://openflights.org/Airport/2064"   "http://openflights.org/Airport/2061"   :has_flight_to  airline:"Saudi Arabian Airlines"        country:"Saudi Arabia"  plane:"Airbus A320"
    "http://openflights.org/Airport/3393"   "http://openflights.org/Airport/3394"   :has_flight_to  airline:Huaxia  country:China   plane:"Canadair Regional Jet 200"
    ..


## Graph Queries

Generate PGX format data.

    $ pg2pgx output/openflights.pg output/openflights/openflights

Launch PGX.

    $ pgx

Load data.

    pgx> G = session.readGraphWithProperties("openflights.pgx.json")
    "openflights.pgx.nodes" has been created.
    "openflights.pgx.edges" has been created.
    "openflights.pgx.json" has been created.

Query

    pgx> G.queryPgql(" \
           SELECT a1.name, a2.name, f.airline, f.plane \
           WHERE (a1)-[f:has_flight_to]->(a2), a1.city='Osaka', f.country='Japan' \
         ").print()


## Graph Algorithms

pagerank


query


## Visualization

    pg2neo output/openflights/openflights.pg output/openflights/openflights
