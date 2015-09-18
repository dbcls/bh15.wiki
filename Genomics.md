# Genomics

* Human genome variation and biomedical information
  * VCF as SPARQL (Jerven; see RDF/LOD section) 
  * [Reference genome graph](https://github.com/dbcls/bh15/wiki/Reference-genome-graph) (Colin, Benedict, Toshiaki, Suzuki, [MarkW (interested)], Tudor [interested], Atsuko[interested], Raoul [interested])

* Other animal, plant and microbial genomics with phenotypes and orthology[erick: interested in the plant applications]
  * [Linking fossils and bioinformatics](https://github.com/dbcls/bh15/wiki/Linking-fossils-and-bioinformatics)
* Orthology: ontology standardization, data conversion, application development (Hirokazu Chiba, Jesualdo Fernandez-Breis, Ikuo Uchiyama, Hiroyo Nishide, Shin Kawano, AC Yoshizawa, Yu-ki Moriya; interested T Kawashima, S Kawashima, Erick)
  * [Orthology databases](https://docs.google.com/spreadsheets/d/1QNBD67P-CUbmz_NNOkikNYsuV2bL9zzauToFDZeLib4/edit#gid=0)
  * [Ontology documents and issues](https://github.com/dbcls/bh15/wiki/OrthologyOntology) [OWLDOC](http://mbgd.genome.ad.jp/ontology/OWLDOC/)
  * [Policy for identifiers](https://docs.google.com/document/d/1adyaUfjeVr9FFWg2UijLNvei7Bd0ul1zKVJkGKf8H10/edit?usp=sharing)
  * [Tests multiple datasets] (https://github.com/dbcls/bh15/wiki/Test-Orthology-Datasets)
  * [Application development](http://mbgd.genome.ad.jp/sparql/docs/incl_taxon.png)
  * Evaluation of performance: single repository vs multiple repositories, datasets (not addressed)
  * Orthology and Uniprot (not addressed)
  * [KEGG OC RDF application] (https://github.com/dbcls/bh15/wiki/KEGG-OC-RDF-Application)
* Public NGS data
  * DBCLS SRA update (Takeru Nakazato, Oishi)
  * AOE update: Inclusion of RNA-seq data in SRA (Bono, Nakazato, Oishi)
* GGGenome & CRISPRdirect update (Yuki Naito)
  * Results:
    * [GGGenome](http://GGGenome.dbcls.jp/) sequence searcher now supports [220+ genomes](http://GGGenome.dbcls.jp/en/help.html#genomelist)!
      * Newly added:
        * Xenopus laevis genome, XenBase/JGI 9.1
        * Xenopus tropicalis genome, XenBase/JGI 9.0
        * Ciona intestinalis genome, KH (Jul, 2008)
        * S. purpuratus genome, Spur_v3.1 (Jun, 2011)
        * Hydra genome, h7 (Aug, 2008)
        * Hydra genome, Hydra_RP_1.0 (Oct, 2009)
        * Brassica napus genome, Genoscope v4.1 (Aug, 2014)
        * Lotus japonicus genome, build 3.0 (Aug, 2015)
        * Nicotiana benthamiana genome, v1.0.1 (Jul, 2014)
        * Vigna angularis genome, ver3 (Nov, 2011)
        * Raphanus sativus genome, RSA_r1.0 (May, 2014)
        * Populus trichocarpa genome, v3.0
    * [CRSIRPdirect](http://crispr.dbcls.jp/), target-specific guide RNA design for CRISPR
      * Incorporating 220+ genomes (CRISPRdirect uses GGGenome API & Jellyfish k-mer counter)
        * GGGenome API (done)
        * Creating Jellyfish hash tables (in progress...)
* Liftover Allele Frequencies of Japanese 1200 exome [HGVD](http://www.genome.med.kyoto-u.ac.jp/SnpDB/) from hg19 to hg38 [Hiro Mishima]

# Day 1

Participants: Foo Bar, ... (please add github handle, e.g. [@rvosa](http://github.com/rvosa))

# Day 2
###
* Discuss ideas for the Linking fossils and bioinformatics
* Surveyed the anatomy ontology for invertebrates. 
    [[AnatomyOntologyForMetazoan]]

# Day 4

* Discuss ideas for the Linking fossils and bioinformatics.
In a lot of case, Fossil records on the website of museums give no information about absolute time. Instead, they shows the geologic Era/Stage in which the fossil was occurred. The geologic time range of layers are decided by International Commission on Stratigraphy. And the data is open by their web-site. http://stratigraphy.org/index.php/ics-gssps. But the data format is by Books/PDF/HTML or other classic styles only. If these data has opened by other usable styles, it would be more convenient.

* => We found a possible database/endpoint for this. A geologic timescale ontology and service
SJD Cox & SM Richard [2014]. This group create an endpoint for access to the above data.
http://www.researchgate.net/publication/262936829_A_geologic_timescale_ontology_and_service

1. ￼ as a static file at http://resource.geosciml.org/vocabulary/timescale/isc{year}
2. through a SPARQL endpoint at http://resource.geosciml.org/sparql/isc{year}
3. at a SISSvoc service at http://auscope‐services.arrc.csiro.au/sissvoc/isc{year}/collection

 Example Pipeline 

 "Fossil Sample with Layer"  + "endpoint( resource.geosciml.org/sparql )" =>  "Time Range"

  ( 250,000 fossils from Florida Museum, etc.)
  ( The International Commission on Stratigraphy )

# Day 5

![figure](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxrYXdhc2hpbWEzOHxneDo2YzMwODY4YTU0YjVjMWE4)

![](https://a2179e62-a-62cb3a1a-s-sites.googlegroups.com/site/kawashima38/home/writingtable/uni-leiwo-lini-yongita-xi-tong-guan-xi-jie-xishisutemuno-kai-fa/fossil_records.key.jpg?attachauth=ANoY7coGhx23W9W2MJf8B6sK7RwZgMHF7302TjT0MaCzoMFle0Dit-cG7OTtWa12nakY50y1xHO3RR3Nrd92RGzzbOM2l7znQwake6ZwbEfx7N00nl5eh5QcjVFhlIoXZvNr4u-IFlvQzzc6-x-PDHSDRVFGcJxGDpM88Nvb7kIHtbATrz_YaFoTqF88m1au7PZtXb9Er4z3aKvY5vpETuqFkrLZ5sHfYllnf9KWd71dAFvFym_bczz50Fb18b6TPWVwzW8OEy-xsjS-j8pBIAz4VLcacxShAybh_KqzB28QMuu9K90GkYY8qmZBRNTQKpryaHV-u_N8K6MK-mhS1XARpflgIJCSxA%3D%3D&attredirects=0)

###Liftover HGVD
* see [[HGVDinHg38]]