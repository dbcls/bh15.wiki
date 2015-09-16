[BH15 wiki top](https://github.com/dbcls/bh15/wiki)

[Back to Genomics page](https://github.com/dbcls/bh15/wiki/Genomics)

## Documentation

### Permanent URL

http://purl.org/net/orth  ==> http://miuras.inf.um.es/ontologies/oo.owl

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


## Issues

**TaxRange**

Currently, some resources provide the taxonomic range using a generic tag in OrthoXMl which allows to create additional properties:
<property name="TaxRange" value="Chiroptera"/>

OMA is one of the resources providing this information in this way, but as a string. We suggest to add another property to include the taxRangeID, when available:
<property name="TaxRangeID" value="9397"/>

Then, the tax range in the ontology is a class with one datatype property containing the name and an optional object property which would link to the taxon
