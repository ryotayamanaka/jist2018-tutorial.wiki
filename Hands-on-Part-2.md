[[Home]] >

Databases storing property graph model data is known as "graph databases",
one of no-sql database management systems. Graph databases are getting
more popular, while there's no standards in query language, data format,
and mapping definition.

* [Triplestores & Graph Databases](https://docs.google.com/presentation/d/1FydWibVTeGOBdKB036EUIM9FgJkw2nrCOJ0JXuJbs5E/edit#slide=id.g3df7f73246_0_76)

## Property Graph (PG)

In property graph model, each node and edge can have a list of key-value pairs.

![screen shot 2018-11-25 at 15 28 59](https://user-images.githubusercontent.com/4862919/48976225-e4588f00-f0c6-11e8-8380-67855f544161.jpg)

The RDF dataset generated in Part 1 can be converted to the following property graph for example.

![screen shot 2018-11-25 at 21 22 40](https://user-images.githubusercontent.com/4862919/48979029-45e52180-f0f8-11e8-86b1-a1bf6b8585e3.jpg)

## Graph Queries

**No standard query language yet!**

* [An overview of Graph database query languages](https://developer.ibm.com/dwblog/2017/overview-graph-database-query-languages/)
* [The GQL Manifesto](https://gql.today/)

Try Neo4j:

* http://3.112.20.175:7474/browser/
* neo4j/password

Some sample queries:

    MATCH (src:airport { iata: 'NRT' }),(dst:airport { iata: 'AAX' }), p = shortestPath((src)-[:has_flight_to*]-(dst))
    RETURN p

10 airports connected to Narita.

    MATCH p=(n1:airport{iata:"NRT"})-[r]-(n2) RETURN p LIMIT 10

Shortest Path

    CALL algo.betweenness.stream('airport','has_flight_to',{direction:'out'})
    YIELD nodeId, centrality

    MATCH (port:airport) WHERE id(port) = nodeId

    RETURN port.name AS port,centrality
    ORDER BY centrality DESC;

## Graph Algorithms

* [Graph Queries and Algorithms e.g. Oracle Labs PGX](https://github.com/ryotayamanaka/pgx-training/blob/master/slides/oracle-labs-pgx_20180808_image.pdf)

Launch PGX.

    $ pgx

Load data.

    pgx> G = session.readGraphWithProperties("openflights.pgx.json")

Query

    G.queryPgql("""
      SELECT DISTINCT a1.name, a2.name
      WHERE (a1 WITH name != '')-[has_flight_to]-(a2 WITH name != '')
    """).print(10)

Airport in Osaka

    pgx> G.queryPgql("""
           SELECT a1.name, a2.name, f.airline, f.plane
           WHERE (a1)-[f:has_flight_to]->(a2), a1.city='Osaka', f.country='Japan'
         """).print()

Betweenness centrality

    pgx> analyst.vertexBetweennessCentrality(G)
    pgx> G.queryPgql("""
           SELECT n.name, n.betweenness
           WHERE (n WITH name != '') ORDER BY n.betweenness DESC
         """).getResults()

## PG Data Format

**No standard property graph data format yet!**

GraphML, GraphSON, GML are often used for describing PG data.

`GraphML`

    <?xml version="1.0" encoding="UTF-8"?>
    <graphml xmlns="http://graphml.graphdrawing.org/xmlns">
        <key attr.name="number" attr.type="integer" for="node" id="number"/>
        <key attr.name="label" attr.type="string" for="edge" id="label"/>
        <graph edgedefault="directed">
            <node id="1">
                <data key="number">2</data>
            </node>
            <node id="2">
                <data key="number">45</data>
            </node>
            <node id="3">
                <data key="number">83</data>
            </node>
            <edge target="2" source="1">
                <data key="label">this graph</data>
            </edge>
            <edge source="3" target="2">
                <data key="label">forms a</data>
            </edge>
            <edge target="1" source="3">
                <data key="label">triangle</data>
            </edge>
        </graph>
    </graphml>

`GraphSON`

    {
      "nodes":[
        {"_id":101, "_label":"person", "name":"Barack Obama", "country":"United States"}
      , {"_id":101, "_label":"person", "name":"Shinzo Abe", "country":"United States"}
      ],
      "edges":[
        {"_from":101, "_to":104, "_label":"admires", "score":20.0, "since":2015}
      , {"_from":102, "_to":103, "_label":"collaborates", "since":2010}
      ]
    }

[PG](https://github.com/g2gml/about/wiki/PG-Format) is a new format we are proposing.

`PG`

    # NODES
    101  :person  name:"Barack Obama"  country:"United States"
    102  :person  name:"Shinzo Abe"  country:Japan

    # EDGES
    101  ->  104  :admires  score:20.0  since:2015
    102  ->  103  :collaborates  since:2010

## Possible Mapping Method

**No standard Table-PG / RDF-PG mapping yet!**

cf.

* [Oracle, Property Graph Views on an RDF Graph](https://docs.oracle.com/en/database/oracle/oracle-database/18/spgdg/using-property-graphs-oracle-database.html#GUID-24C684A5-8A18-45F3-9F0D-A8F7CCF964BE)
* [Create custom graph view over your RDF data](http://graphdb.ontotext.com/free/devhub/custom-graph-views.html#)

[G2GML](https://github.com/g2gml/g2g) is a method to define
mapping from RDF graphs to property graphs ([details](https://g2gml.readthedocs.io/en/latest/contents/g2gml.html)).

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

According to the mapping above, create property graph format data using `g2g` command ([details](https://g2gml.readthedocs.io/en/latest/contents/g2g-mapper.html)).

    $ cd ~/work/jist2018-tutorial
    $ alias g2g='docker run --rm -v $PWD:/work g2gml/g2g:0.3.3 g2g'
    $ g2g scripts/g2gml/openflights.g2g output/openflights.nt -o output/

`openflights.pg`

    "http://openflights.org/Airport/1926"	:airport	name:"Owen Roberts International Airport"	iata:GCM	city:Georgetown
    "http://openflights.org/Airport/18"	:airport	name:"Reykjavik Airport"	iata:RKV	city:Reykjavik
    "http://openflights.org/Airport/9889"	:airport	name:"Melangguane Airport"	iata:MNA	city:Melonguane
    ...
    "http://openflights.org/Airport/3395"  ->  "http://openflights.org/Airport/3392"  :has_flight_to  airline:"Shenzhen Airlines"  country:China  plane:"Airbus A319"
    "http://openflights.org/Airport/2064"  ->  "http://openflights.org/Airport/2061"  :has_flight_to  airline:"Saudi Arabian Airlines"  country:"Saudi Arabia"  plane:"Airbus A320"
    "http://openflights.org/Airport/3393"  ->  "http://openflights.org/Airport/3394"  :has_flight_to  airline:Huaxia  country:China  plane:"Canadair Regional Jet 200"
    ...

`.pg` files can be converted into Neo4j or PGX loading file format ([details](https://g2gml.readthedocs.io/en/latest/contents/pg-converters.html)).

Generate Neo4j format data.

    $ alias pg2neo='docker run --rm -v $PWD:/work g2gml/pg:0.3.4 pg2neo'
    $ pg2neo output/openflights.pg -o output/

Generate PGX format data.

    $ alias pg2pgx='docker run --rm -v $PWD:/work g2gml/pg:0.3.4 pg2pgx'
    $ pg2pgx output/openflights.pg -o output/

## Change Logs

* 2019-05-01: Updated g2g / pg versions (to 0.3.3 / 0.3.4) and modified .pg format accordingly.