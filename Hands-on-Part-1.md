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



### RDF View