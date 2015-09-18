# Day 5 (9/18)

## Group name

## AtMet metabolomics
### The goal
Constructing Arabidopsis metabolome database, AtMetExpress (http://atmetexpress.riken.jp/).

### Developing a webapp with R/shiny (Atushi Fukushima & Kozo Nishida)
- developed a webapp called PVT (Prime Visualization Tool) with shiny framework and have fixed some bugs. As an example, we constructed a toy app for correlatio network based on d3Network. You will be able to check https://github.com/afukushima/PVT.

- examined SummarizedExperiment container in Bioconductor to use assay- and meta-data integratively in AtMetExpress see https://github.com/afukushima/PVT/tree/master/data/SummarizedExperiment.

- discussed possibility of use of SummarizedExperiment into RDF format. When combining ISAtab (http://www.isa-tools.org/) with SummarizedExperiment, it is partially possible to convert metadata into RDF using LinkedISA (http://isa-tools.github.io/linkedISA/) - a conversion tool from ISA-Tab to the RDF. It would be of great help to us.

- integrated "pathview" (http://www.bioconductor.org/packages/release/bioc/html/pathview.html) bioconductor package with PVT. pathview can visualize metabolome profiles based on KEGG pathway-IDs. We will continue to embed pathview images to PVT. However, we aware that the use of KEGG pathway map requires a license agreement.

- created R package for linkdb RDF client (https://github.com/kozo2/linkdbRDF) to integrate multiple identifiers of major compound databases like PubChem CID, KEGG, and KNApSAcK. This helped our curation of metabolite information, especially plant secondary metabolites like flavonoids and glucosinolates.


## PIERO Reaction Ontology
* Data curation (adding/correcting more terminology)

** Data format to add more reactions

* RDF standardization (following the guidelines)

** Definition page for predicates

* R package distribution (for the benefit to the potential users)

## Glycomics
* https://docs.google.com/presentation/d/1GNCjlWXGvYpQrX-rbSHRseVQQkkJNiLMGNGJruoUq5w/edit#slide=id.p

## Proteomics