PathwayQuery
===========
[![GitHub license](http://dmlc.github.io/img/apache2.svg)](./LICENSE)

This is free, open source, standalone tool to create simple directed graphs using the [Reactome Graph Database](http://reactome.org/pages/documentation/developer-guide/graph-database/) and [Uniprot](http://www.uniprot.org/).

From the definition, a directed Graph __G = (V, A)__ is formed by a set of Vertices __V__ and a set of Arcs __A__, where arcs are directed connections between the vertices. In our case, the Vertices are [Reviewed Human Proteins](http://www.uniprot.org/uniprot/?query=*&fil=organism%3A%22Homo+sapiens+%28Human%29+%5B9606%5D%22+AND+reviewed%3Ayes) and the Arcs are Protein Interactions.

The protein interactions can be of several types. First, two proteins __P1__ and __P2__ interact if both are members of the same complex or set in Reactom. Second, they interact if both belong to the same reaction and perform different roles in the reaction. The possible roles for a protein in a reaction are: input (reactant), output (product), catalyst and regulator. For example, __P1__ is Reactant (input) and __P2__ is Product (output); or __P1__ is Catalyst and __P2__ is Product (output). Note that these interactions are represented by directional edges (arcs), because the roles are fixed for __P1__ and __P2__. For a full list of the possible edge types in the graph check the [configuration](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Configuration#types-of-edges). 

Some protein interactions, like being complex neighbours, are bidirectional, in which case two arcs are used to represent this interaction, one from __P1__ to __P2__ and one from __P2__ to __P1__.

There is a version implemented in R and another in Java.

### Java Version

* [Input and Output](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Input-Output)
* [Set up](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Set-up)
* [Configuration options](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Configuration)
* [How to run](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-How-to-run)





