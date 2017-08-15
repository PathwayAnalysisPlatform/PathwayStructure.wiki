PathwayQuery
===========
[![GitHub license](http://dmlc.github.io/img/apache2.svg)](./LICENSE)

This is a standalone tool written in Java, to create simple graphs from the knowledge in the Reactome Graph Database.
From the definition, a Graph __G = (V, E)__ is formed by a set of Vertices __V__ and a set of Edges __E__.

In our case, the resulting Graph is formed by a set of Proteins as Vertices and Protein Interactions as Edges.

For more information, you can consult the following pages:
* [Set up](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Set-up)
* [How to run](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-How-to-run)
* [Configuration options](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Configuration)
* [Implementation](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Implementation)
The objective of this project is to extract graphs related to proteins or reactions from the data contained in the Reactome Graph database.

There is a version implemented in R and another in [Java](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Features).

#### Input
The input is a list of proteins represented by their Uniprot Accession number.
#### Output
The result graph is a ".sif" file. The graph represents the whole proteome available in Reactome or the interactions of a set of proteins. If an input fil is specified, then the graph represents the connections between those input proteins.
