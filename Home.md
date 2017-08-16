PathwayQuery
===========
[![GitHub license](http://dmlc.github.io/img/apache2.svg)](./LICENSE)

This is a standalone tool written in Java, to create simple directed graphs from the knowledge in the Reactome Graph Database. 

From the definition, a directed Graph __G = (V, A)__ is formed by a set of Vertices __V__ and a set of Arcs __A__, where arcs are directed connections between the vertices. In our case, the resulting Graph is formed by a set of Human Proteins as Vertices and Protein Interactions as Arcs.

The protein interactions can be of several types relating to their roles in the reactions in Reactome. We say two proteins __P1__ and __P2__ are interacting if both belong to the same reaction __R__ and have different roles. For example, __P1__ is Reactant (input) and __P2__ is Product (output); or __P1__ is Catalyst and __P2__ is Product (output). Note that these interactions are represented by directional edges (arcs), because the roles are fixed for __P1__ and __P2__. For a full list of the possible edge types in the graph check the [configuration](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Configuration#types-of-edges). 

Some protein interactions, like being complex neighbours, are bidirectional, in which case two arcs are used to represent this interaction, one from __P1__ to __P2__ and one from __P2__ to __P1__.

There is a version implemented in R and another in [Java](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Features).




### Java implementation

* [Set up](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Set-up)
* [How to run](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-How-to-run)
* [Configuration options](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Configuration)





