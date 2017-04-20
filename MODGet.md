This is a java class to get the list of proteins that can have a specific modification.
The PTMs are identified using the [PSIMOD Ontology](https://www.ebi.ac.uk/ols/ontologies/mod).

### INPUT
* PSIMOD id: A 5 digit number.
* OUTPUT file: [Path] + file name.

### OUTPUT
A file containing a list of proteins that can have the specified modification or sub types of that modification in the ontology hierarchy. Only following the "protein modifications by chemical process".

### Command line

|        Parameter     | Type | Description |
| ------- | --- | --- |
| `-m,--mod` | Integer |  The PSIMOD id for the Post Translational Modification that will be used <br />to select the proteins that can have that modification. |
| `-o,--output` | String |  Output file path and name. |

Example: 
~~~~
java -cp PathwayQuery-0.3.jar no.uib.tools.MODGet -m 00000 -o ./output.txt
~~~~