# Day 5 (9/18)

## Group name

## AtMet metabolomics
### The goal
Constructing Arabidopsis metabolome database, AtMetExpress (http://atmetexpress.riken.jp/).

### Metabolite curation in AtMet metabolome data set and reconstruct pathway from the metabolite (Toshiaki Tokimatsu, Kozo Nishida)
[Summary PDF](https://drive.google.com/file/d/0B3PBRoJuYfobN1RuX29rblE2RzA/view?usp=sharing)

#### Compound curation
We have a plan to publish our inhouse plant secondary pathway maps to wikipathways. We needed pathway information about flavonoid modifications in Arabidopsis, because existing pathway databases like KEGG and PlantCyc contained information on general flavonoid pathways. Here, we partially achieved the curation of flavonoid biosynthesis pathway in Arabidopsis. The curated flavonoids include ~100 different compounds from AtMetExpress, KNApSAcK (http://kanaya.naist.jp/KNApSAcK/), and PlantMetabolomics.org (http://plantmetabolomics.vrac.iastate.edu/ver2/). See http://www.wikipathways.com/index.php/Pathway:WP3411. We will continue to expand this pathway, especially flavonoid modification steps. THen our pathway information will be reviewd by curator in Wikipathways. We hope that Wikipathways will convert them into RDF format (http://rdf.wikipathways.org/).

#### Link ID references
We had tried to create cross reference table for the compounds in these maps using linkdbRDF package created by Nishida-san. Finally we got PubChem, Nikkaji, ChEBI, ChEMBL, and KNApSAcK IDs from KEGG IDs with linkdbRDF. Automatically link is not enough assign depends on several DB now malual curation is ongoing. This helped pathway curation of flavonois and glucosinolates in Arabidopsis. 

### Developing a webapp with R/shiny (Atushi Fukushima & Kozo Nishida)
- developed a webapp called PVT (Prime Visualization Tool) with shiny framework and have fixed some bugs. As an example, we constructed a toy app for correlation network based on d3Network. You will be able to check https://github.com/afukushima/PVT.

- examined SummarizedExperiment container in Bioconductor to use assay- and meta-data integratively in AtMetExpress see https://github.com/afukushima/PVT/tree/master/data/SummarizedExperiment.

- discussed possibility of use of SummarizedExperiment into RDF format. When combining ISAtab (http://www.isa-tools.org/) with SummarizedExperiment, it is partially possible to convert metadata into RDF using LinkedISA (http://isa-tools.github.io/linkedISA/ , a conversion tool from ISA-Tab to the RDF).

- integrated "pathview" (http://www.bioconductor.org/packages/release/bioc/html/pathview.html) bioconductor package with PVT. pathview can visualize metabolome profiles based on KEGG pathway-IDs. We will continue to embed pathview images to PVT. (However, we aware that the use of KEGG pathway map requires a license agreement.)

- created R package for linkdb RDF client (https://github.com/kozo2/linkdbRDF) to integrate multiple identifiers of major compound databases like PubChem CID, KEGG, and KNApSAcK. This helped our curation of metabolite information, especially plant secondary metabolites like flavonoids and glucosinolates.


## PIERO Reaction Ontology
* Data curation (adding/correcting more terminology)

 Data format to add more reactions

* RDF standardization (following the guidelines)

 Definition page for predicates


## Glycomics (Aoki, Paul; Bolton, Evan; Fu, Gang; Kawashima, Shuichi; Kinjo, Akira; Kotera, Masaaki; Kushida, Tatsuya; Lütteke, Thomas; Matsubara, Masaaki; Okuda, Shujiro; Shinmachi, Daisuke; Tokimatsu, Toshiaki; Yamada, Issaku)
* https://docs.google.com/presentation/d/1GNCjlWXGvYpQrX-rbSHRseVQQkkJNiLMGNGJruoUq5w/edit#slide=id.p

## Proteomics (Shin Kawano, Yuki Moriya, Shujiro Okuda, Tsuyoshi Tabata, Akiyasu C. Yoshizawa, interested: Shuichi Kawashima)

### Objective
* listing required metadata for jPOST submission
* developing RDF schema and ontology of them
 * [jPOST structure](http://data.dbcls.jp/~kawano/BH15/proteome/jpost.png)
 * [TODO graph](http://data.dbcls.jp/~kawano/BH15/proteome/map.pdf)
 * [jPOST repository](http://bioinfo.med.niigata-u.ac.jp/jpost_repository/)

### Day 1
* We discussed about metadata for submitting to jPOST. (SK, YM, SO, TT, ACY)
 * We made a [list](https://docs.google.com/spreadsheets/d/1qHJOUzgGe8VfohvV7DK_V-Srl5aZGpl6P_iSsBEeVuE/edit#gid=501851780) of metadata candidates.

### Day 2
* ACY and TT visited Kyushu University to discuss about it with our 'wet' collaborator.
 * We updated the [list](https://docs.google.com/spreadsheets/d/1qHJOUzgGe8VfohvV7DK_V-Srl5aZGpl6P_iSsBEeVuE/edit#gid=1530460384) of metadata candidates.

### Day 3-5
* We (mainly SK) have developed jPOST RDF [schema](https://drive.draw.io/#G0BwK2V_eTQIUNNDdyV0VQTnZmckk) and [ontology](https://github.com/orenogithub/BH15/blob/master/jpost/jpost_pure.owl). But not yet finished.
 * ![jPOST RDF schema](https://github.com/orenogithub/BH15/blob/master/jpost/jpostRDFschema.png)