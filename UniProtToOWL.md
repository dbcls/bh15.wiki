# UniProtToOWL

This is *scratch* buffer dump, ignore...

Patterns to remember:

protein
isoform

Every isoform of XYZ has function GO:123:
isoformOf some XYZ SubClassOf: has-function some GO:123

Some isoform of XYZ has function GO:123:
XYZ SubClassOf: has-isoform some (has-function some GO:123)



SetOfXYZ: set of all proteins XYZ

Transform possibility:
XYZ SubClassOf: has-function some (realized-by only (located-in some GO:321))
=> At least one member of the set is located in membrane
SetOfXYZ SubClassOf: has-member some (located-in some GO:321)


Non-EL closure axioms of SetOfXYZ:
SetofXYZ SubClassOf: has-member only XYZ


SetofXYZ EquivalentTo: { setofxyz }
XYZ SubClassOf: part-of some SetOfXYZ
