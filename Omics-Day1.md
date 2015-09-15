# Day 1 (9/14)

## Group name

Participants: Foo Bar, ...

## AtMet metabolomics
- [x] creating [SummarizedExperiment](http://bioconductor.jp/packages/3.2/bioc/html/SummarizedExperiment.html) for AtMetExpress project

  We tried to convert our dataset called '[MeKO](http://www.ncbi.nlm.nih.gov/pubmed/24828308)' (in Bioconductor's ExpressionSet) into SummarizedExperiment. Using our MetaboLights's metadata ([MTBLS47](http://www.ebi.ac.uk/metabolights/MTBLS47), ISAtab format file) we integrated them with the SummarizedExperiment data.
  [Results](https://github.com/afukushima/PVT/tree/master/data/SummarizedExperiment)

- [x] R package for LinkDB RDF (https://github.com/kozo2/linkdbrdf)
  - get all compound linkdb IDs (https://gist.github.com/kozo2/9427ba01b0542a94114d)
- [ ] sqlite driver for d2rq (from bioconductor sqlite db to RDF)
- [ ] Data curation of Arabidopsis metabolites list in AtMet Database (Arabidopsis metabolome database) (T Tokimatsu)
  - name, IDs (PubChem CID, KEGG, KNApSAcK etc.) (Continuing...) 

## PIERO Reaction Ontology
### RDF standarization
- [x] definition page for predicates
- [x] PIEROutil R package installation with devutil

## Glycomics
### Refinement of Glycomics RDF
* Reviewed GlycoNAVI RDF (S Kawashima)
** give some feedbacks to Issaku
* Reviewed GlyTouCan RDF (S Kawashima)
** give some feedbacks to Shinmachi-san

### PubChem cooperation
* Discussed data exchange options for PubChem and MonosaccharideDB (Evan, Thomas)

### Adding WURCS support to MonosaccharideDB
* Discussed WURCS 2.0 details (Thomas, Issaku)
* Started implementation of WURCS support (Thomas)

### Monosaccharide Ontology
* Discussed options of using SIO terms with Michel (Thomas)
* Added epimer relation to SIO (Michel, Thomas)

## Proteomics
* [jPOST structure](http://data.dbcls.jp/~kawano/BH15/proteome/jpost.png)
* [TODO map](http://data.dbcls.jp/~kawano/BH15/proteome/map.pdf)
* [jPOST repository](http://jpost.org/repository/)
  * [metadata candidates](https://docs.google.com/spreadsheets/d/1qHJOUzgGe8VfohvV7DK_V-Srl5aZGpl6P_iSsBEeVuE/edit#gid=501851780)