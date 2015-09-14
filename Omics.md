* AtMet Arabidopsis metabolome data visualization on pathway (A Fukushima, K Nishida, T Tokimatsu; interested: Mas Kot, E. Bolton)
 * Metabolite curation in AtMet metabolome data set
 * Flavonoids, glucosinolate etc.
 * Name, IDs (PubChem etc.)
 * Serialization of metabolome profiles
 * Make secondary metabolite pathway maps (Wikipathway format)
 * Conversion from Bioconductor sqlite db to RDF with D2RQ

* Glycomics (Thomas, Aoki, Shinmachi, Matsubara, Issaku, E. Bolton, Mas Kot, Okuda, S-Kawashima)
 * Glycan ontology
 * Cooperation (GlyTouCan, MonosaccharideDB, PubChem, PDBj)
 * Data format converter
 * Monosaccharide Ontology
 * Linkage representation (with FALDO)
 * Definition of monosaccharide
 * Representation of 3D structures in RDF (not limited to glycans)
 * Refinement of RDF (GlycoEpitope, GlyTouCan etc.)

* Proteome Database, jPOST (S Kawano, S Okuda, Y Moriya, AC Yoshizawa, T Tabata, [S Kawashima (interested)])
 * Metadata and Ontology

* PIERO reaction ontology (Mas Kot, Y Moriya, T Tokimatsu, I Yamada, A Fukushima, K Nishida)
 * Data curation (adding/correcting more terminology)
 * RDF standardization (following the guidelines)
 * R package distribution (for the benefit to the potential users)

# Day 1

## Group name

Participants: Foo Bar, ...

## AtMet
- [ ] creating SummarizedExperiment for AtMet
- [ ] sqlite driver for d2rq

## PIERO
### RDF standarization
- [ ] definition page for predicates
- [x] PIEROutil R package installation with devutil