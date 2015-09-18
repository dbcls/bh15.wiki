# VCF to RDF Mapping

The team worked to produce an ontology mapping from Variant Call Format (VCF) files to RDF, to facilitate offline conversion of VCF to RDF formats as well as to enable querying VCF files directly with SPARQL.

## BioHackathon Team
* Worked on by [Raoul](https://github.com/helios), [Arto](https://github.com/bendiken), [Kieron](https://www.ebi.ac.uk/about/people/kieron-taylor).
* Based on [previous work](https://github.com/dbcls/bh14/wiki/On-The-Fly-RDF-converter) at BioHackathon 2014 by [Raoul](https://github.com/helios) and [Francesco](https://github.com/fstrozzi).

## Software Produced
* https://github.com/ruby-rdf/rdf-vcf
  * Installable with `jruby -S gem install rdf-vcf`. (Requires JRuby.)
  * Includes a CLI tool called `vcf2rdf` to transform VCF files into RDF in batch processes.
  * Implements an RDF.rb reader for VCF and BCF files, supporting also bgzipped files.
* https://github.com/helios/bio-sparql-otf
