[BH15 wiki top](https://github.com/dbcls/bh15/wiki)

[Back to Genomics page](https://github.com/dbcls/bh15/wiki/Genomics)

### Permanent URL

http://purl.org/net/orth  ==> http://miuras.inf.um.es/ontologies/oo.owl


### Most relevant changes to the ontology
* The new permanent URI of the ontology is used
* Labels and descriptions have been added to all the entities
* Change in the representation of taxonomic range to enable to store both the name and the id.
* We have added a new class SequenceUnit, which is a subclass of TaxonomicUnit and becomes the superclass of Gene, Protein and Subgenes. 
* The class OrthologyGene is removed from the ontology, since we can use sio:Gene.
* The datatypeproperty identifier is replaced by dct:identifier.

### Pending relevant decision
* Do we need to represent the flat/hierarchical nature of a cluster? If so, different classes, property?

### Structure of URIs in the ontology
Options (selected in bold):
* **http://purl.org/net/orth#OrthologyDataset**
* http://purl.org/net/orth#Orthology_Dataset
* http://purl.org/net/orth#OD
* http://purl.org/net/orth#00001

### Naming Format for Classes
Options (selected in bold):
* **FirstFirst**
* First_First
* c_FirstFirst
* cFirstFirst

### Naming Format for Properties
Options (selected in bold):
* **firstFirst**
* dp_FirstFirst
* op_FirstFirst
* dpFirstFirst
* opFirstFirst

