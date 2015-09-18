# Day 5 (9/18)

## Group name

## AtMet metabolomics
### The goal
Constructing Arabidopsis metabolome database, AtMetExpress (http://atmetexpress.riken.jp/).

### Metabolite curation in AtMet metabolome data set and reconstruct pathway from the metabolite (Toshiaki Tokimatsu, Kozo Nishida)

#### Curation of Metabolite name in metabolome data
##### Dataset (ca. 3,300 entry (redundant))
* AtMetExpress development
* Other metabolome data in RIKEN CSRS
* Arabidopsis thaliana metabolite in KNApSAcK
* Arabidopsis metabolome data in PlantMetabolomics.org (Annotation is relatively unreliable)

##### Problem
* Annotation (name) of metabolites are so valid and include mistakes.
* Include many undefined compounds.

##### Foucused to two metabolite groups
* Flavonoids (pigment, genral in plants)
* Glucosinolate (Brassica specific)

##### Curation prosess
1. Manual curation
2. Take non-redundant metabolite set
3. Classify metabolite by data-source

* Lv.1 Metabolite detected by RIKEN CSRS
* Lv.2 Metabolite from KNApSAcK (Not in Lv.1)
* Lv.3 Metabolite from PlantMetaolomics.org (Not in Lv.1,2)
* (All Glucosinolate from litarature)

##### Result
Finsish manual curation of 108 flavonoids and 38 glucosinolates


#### Link the metabolite list to the public databases (KNApSAcK, KEGG, Nikkaji, PubChem, ChEBI, ChEMBL etc.)

#### Reconstruct pathway from the metabolite

### Developing a webapp with R/shiny (Atushi Fukushima & Kozo Nishida)
- developed a webapp called PVT (Prime Visualization Tool) with shiny framework and have fixed some bugs. As an example, we constructed a toy app for correlatio network based on d3Network. You will be able to check https://github.com/afukushima/PVT.

- examined SummarizedExperiment container in Bioconductor to use assay- and meta-data integratively in AtMetExpress see https://github.com/afukushima/PVT/tree/master/data/SummarizedExperiment.

- discussed possibility of use of SummarizedExperiment into RDF format. When combining ISAtab (http://www.isa-tools.org/) with SummarizedExperiment, it is partially possible to convert metadata into RDF using LinkedISA (http://isa-tools.github.io/linkedISA/) - a conversion tool from ISA-Tab to the RDF. It would be of great help to us.

- integrated "pathview" (http://www.bioconductor.org/packages/release/bioc/html/pathview.html) bioconductor package with PVT. pathview can visualize metabolome profiles based on KEGG pathway-IDs. We will continue to embed pathview images to PVT. However, we aware that the use of KEGG pathway map requires a license agreement.

- created R package for linkdb RDF client (https://github.com/kozo2/linkdbRDF) to integrate multiple identifiers of major compound databases like PubChem CID, KEGG, and KNApSAcK. This helped our curation of metabolite information, especially plant secondary metabolites like flavonoids and glucosinolates.


## PIERO Reaction Ontology
* Data curation (adding/correcting more terminology)

 Data format to add more reactions

* RDF standardization (following the guidelines)

 Definition page for predicates

* R package distribution (for the benefit to the potential users)

## Glycomics
* https://docs.google.com/presentation/d/1GNCjlWXGvYpQrX-rbSHRseVQQkkJNiLMGNGJruoUq5w/edit#slide=id.p

## Proteomics (Shin Kawano, Yuki Moriya, Shujiro Okuda, Tsuyoshi Tabata, Akiyasu C. Yoshizawa, interested: Shuichi Kawashima)

* [jPOST structure](http://data.dbcls.jp/~kawano/BH15/proteome/jpost.png)
* [TODO map](http://data.dbcls.jp/~kawano/BH15/proteome/map.pdf)
* [jPOST repository](http://bioinfo.med.niigata-u.ac.jp/jpost_repository/)

### Day 1
* We discussed about metadata for submitting to jPOST. (SK, YM, SO, TT, ACY)
 * We made a [list](https://docs.google.com/spreadsheets/d/1qHJOUzgGe8VfohvV7DK_V-Srl5aZGpl6P_iSsBEeVuE/edit#gid=501851780) of metadata candidates.

### Day 2
* ACY and TT visited Kyushu University to discuss about it with our wet collaborator.
 * We updated the [list](https://docs.google.com/spreadsheets/d/1qHJOUzgGe8VfohvV7DK_V-Srl5aZGpl6P_iSsBEeVuE/edit#gid=1530460384) of metadata candidates.

### Day 3-5
* We (mainly SK) have developed jPOST RDF [schema](https://drive.draw.io/#G0BwK2V_eTQIUNNDdyV0VQTnZmckk) and [ontology](https://github.com/orenogithub/BH15/blob/master/jpost/jpost_pure.owl). But not yet finished.
 * ![jPOST RDF schema](https://github.com/orenogithub/BH15/blob/master/jpost/jpostRDFschema.png)