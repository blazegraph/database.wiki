You can start your acquaintance with Blazegraph™ from Blazegraph
Workbench (a frontend to the NanoSparqlServer), just running it from a
command line.

Download [the latest blazegraph.jar
file](https://github.com/blazegraph/database/releases/latest)
and run it:

    java -server -Xmx4g -jar blazegraph.jar

    ...

    serviceURL: http://127.0.0.1:9999


    Welcome to Blazegraph(tm) by SYSTAP.


    Go to http://localhost:9999/blazegraph/ to get started.

Once it started, the default workbench location is
<http://localhost:9999/blazegraph/>:

![screen12.png](screen12.png "screen12.png")

## Load data

You can load the file **/tmp/blazgraph/data.n3** (for example, get [this
file](https://github.com/SYSTAP/blazegraph-samples/blob/53f615248f33f767d2b259472d84f19452d39aa5/sample-sesame-embedded/src/main/resources/data.n3))
through the "Update" tab:

    load <file:///tmp/blazegraph/data.n3>

![screen11.png](screen11.png "screen11.png")

## Query data

You can issue SPARQL queries through the "Query" tab:

    select * where { <http://blazegraph.com/blazegraph> ?p ?o }

![screen13.png](screen13.png "screen13.png")