# Making existing data available via SPARQL


# Existing tools

* [bio-vcf](https://github.com/pjotrp/bioruby-vcf)
* [tabix](http://www.htslib.org/doc/tabix.html)

# Use case

* How many SNPs within a gene model or upstream region
* what is know about those genes (previous annotation related to disease?)
* Given X number of VCF files, each with an associated phenotype, which variants do they have in common.


# Day 1

Update of sparql-otf approach of bh14 in [ruby](https://github.com/helios/bio-sparql-otf)
Adapting sparql-bed prototype to vcf and also newer sparql [engine](https://github.com/JervenBolleman/sparql-vcf).
Some [issues remain](https://github.com/JervenBolleman/sparql-vcf/issues/3) for the sesame 4+picard approach to sparql-otf in java.


