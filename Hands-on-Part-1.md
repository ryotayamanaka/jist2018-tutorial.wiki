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



### R2RML

![screen shot 2018-11-22 at 18 19 39](https://user-images.githubusercontent.com/4862919/48893228-34471400-ee83-11e8-8ba3-b687fb8a2df0.jpg)

### RDF View

![screen shot 2018-11-22 at 18 13 49](https://user-images.githubusercontent.com/4862919/48892965-95bab300-ee82-11e8-9bd3-06df0ee00eb1.jpg)