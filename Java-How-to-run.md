* Open a command prompt located in the folder that contains the "PathwayQuery-X.X.jar" file.
* (optionally) Create a file called "config.txt" in the same folder, and set the desired values for the [configuration parameters](https://github.com/bramburger/PathwayProjectQueries/wiki/Java-Config).
* Execute the following instruction in the command prompt: 
~~~~
java -jar PathwayQuery-X.X.jar [options]
~~~~
* The result ".sif" file will be in the same location as the ".jar" file by default, or in the folder specified by the configuration file. 

#### Input


The Graph can be created for the whole SwissProt proteins
Input is optional. If no input is provided, then all the SwissProt proteins in Uniprot. Then, if input is provided, it is a list of proteins represented by their Uniprot Accession number. Example:
~~~~
P47211
O43603
O75325
P37288
Q8IWW8
Q9BZL3
P00736
P18505
P09871
P16118
P55317
P62341
Q9NZ43
Q96HH6
Q9Y2Y9
P43694
Q9UGH3
P40199
P14778
~~~~
#### Output
The result graph is a ".sif" file. The graph represents the whole proteome available in Reactome or the interactions of a set of proteins. If an input fil is specified, then the graph represents the connections between those input proteins.



## Examples

#### Extract graph where all proteins are participants of reactions that have a publication reference before/at some year.
#### Extract graph where the input set of proteins are participants of reactions with a reference publication before some year.
Example Input:
~~~~

~~~~
Command:
~~~~

~~~~
Example Output:
~~~~

~~~~
#### Extract graph where the input set of proteins are participants of reactions with a reference publication from a specific year.
