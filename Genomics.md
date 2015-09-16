# Genomics

* Human genome variation and biomedical information
  * VCF as SPARQL (Jerven; see RDF/LOD section) 
  * Reference genome graph (Colin, Benedict, Toshiaki, Suzuki, [MarkW (interested)], Tudor [interested], Atsuko[interested], Raoul [interested])

* Other animal, plant and microbial genomics with phenotypes and orthology[erick: interested in the plant applications]
  * [Linking fossils and bioinformatics](https://github.com/dbcls/bh15/wiki/Linking-fossils-and-bioinformatics)
* Orthology: ontology standardization, data conversion, application development (Hirokazu Chiba, Jesualdo Fernandez-Breis, Ikuo Uchiyama, Hiroyo Nishide, Shin Kawano, AC Yoshizawa, Yu-ki Moriya; interested T Kawashima, S Kawashima, Erick)
  * [Ontology documents and issues](https://github.com/dbcls/bh15/wiki/OrthologyOntology)
    * [OWLDOC](http://mbgd.genome.ad.jp/ontology/OWLDOC/)
  * [Orthology databases](https://docs.google.com/spreadsheets/d/1QNBD67P-CUbmz_NNOkikNYsuV2bL9zzauToFDZeLib4/edit#gid=0)
  * [Policy for identifiers](https://docs.google.com/document/d/1adyaUfjeVr9FFWg2UijLNvei7Bd0ul1zKVJkGKf8H10/edit?usp=sharing)
  * [Tests multiple datasets] (https://github.com/dbcls/bh15/wiki/Test-Orthology-Datasets)
  * Evaluation of performance: single repository vs multiple repositories, datasets
  * Orthology and Uniprot
  * KEGG OC RDF application
* Public NGS data
  * DBCLS SRA update (Takeru Nakazato, Oishi)
  * AOE update: Inclusion of RNA-seq data in SRA (Bono, Nakazato, Oishi)
* GGGenome & CRISPRdirect update [Yuki Naito]
* Liftover Allele Frequencies of Japanese 1200 exome [HGVD](http://www.genome.med.kyoto-u.ac.jp/SnpDB/) from hg19 to hg38 [Hiro Mishima]

# Day 1

Participants: Foo Bar, ... (please add github handle, e.g. [@rvosa](http://github.com/rvosa))

# Day 2
###
* Discuss ideas for the Linking fossils and bioinformatics
* Surveyed the anatomy ontology for invertebrates. 
    [[AnatomyOntologyForMetazoan]]

###Liftover HGVD
Participants: [@misshie](http://github.com/misshie)
* HGVD was converted into a VCF file. See https://github.com/misshie/hgvd2annovar
* Trying to use CrossMap at http://crossmap.sourceforge.net/ - worked well. 1000 in 478k entries were unmapped. Try to remap using BLAT.