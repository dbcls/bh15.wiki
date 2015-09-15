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

# Day 1 (9/14)

## Group name

Participants: Foo Bar, ...

## AtMet
- [x] creating [SummarizedExperiment](http://bioconductor.jp/packages/3.2/bioc/html/SummarizedExperiment.html) for AtMetExpress project

  We tried to convert our dataset called '[MeKO](http://www.ncbi.nlm.nih.gov/pubmed/24828308)' (in Bioconductor's ExpressionSet) into SummarizedExperiment. Using our MetaboLights's metadata ([MTBLS47](http://www.ebi.ac.uk/metabolights/MTBLS47), ISAtab format file) we integrated them with the SummarizedExperiment data.
  [Results](https://github.com/afukushima/PVT/tree/master/data/SummarizedExperiment)

- [ ] R package for LinkDB RDF
  - [ ] get all compound linkdb IDs (https://gist.github.com/kozo2/9427ba01b0542a94114d)
- [ ] sqlite driver for d2rq

## PIERO
### RDF standarization
- [x] definition page for predicates
- [x] PIEROutil R package installation with devutil

## Glycomics
### Refinement of Glycomics RDF
* Reviewed GlycoNAVI RDF (S Kawashima)
** give some feedbacks to Issaku
* Reviewed GlyTouCan RDF (S Kawashima)
** give some feedbacks to Shinmachi-san

## Proteomics
* [jPOST structure](http://data.dbcls.jp/~kawano/BH15/proteome/jpost.png)
* [TODO map](http://data.dbcls.jp/~kawano/BH15/proteome/map.pdf)
* [jPOST repository](http://jpost.org/repository/)
  * [metadata candidates](https://docs.google.com/spreadsheets/d/1qHJOUzgGe8VfohvV7DK_V-Srl5aZGpl6P_iSsBEeVuE/edit#gid=501851780)

[[Omics-Day2]]
# Day 2 (9/15)

## Glycomics
### Refinement of Glycomics RDF
* Reviewed WURCS RDF (S Kawashima)
** give some feedbacks to Issaku




