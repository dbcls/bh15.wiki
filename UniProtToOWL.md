# UniProtToOWL

Given protein XYZ, we generate
* class XYZ (instances are one protein)
* class XYZ_all (instance is the set of all XYZ proteins in the universe)
* class XYZ_isoform for all isoforms of XYZ
* class XYZ_generic (the 'generic' form of the protein, orthology group)

We also generate the following axioms:
* `XYZ SubClassOf: XYZ_generic`
* `XYZ_isoform SubClassOf: XYZ`
* `XYZ_isoform SubClassOf: isoform-of some XYZ`
* `XYZ SubClassOf: member-of some XYZ_all`
* `XYZ_all SubClassOf: { xyz }` [XYZ_all is a singleton class]

Then, we can do the following:
* Every isoform of XYZ has function GO:123: `isoformOf some XYZ SubClassOf: has-function some GO:123`

* Some isoform of XYZ has function GO:123: `XYZ SubClassOf: has-isoform some (has-function some GO:123)`

Transform possibility:
XYZ SubClassOf: has-function some (realized-by only (located-in some GO:321))
=> At least one member of the set is located in membrane
SetOfXYZ SubClassOf: has-member some (located-in some GO:321)


Non-EL closure axioms of SetOfXYZ:
SetofXYZ SubClassOf: has-member only XYZ


SetofXYZ EquivalentTo: { setofxyz }
XYZ SubClassOf: part-of some SetOfXYZ
