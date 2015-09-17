# Liftover HGVD allele frequency DB
* Participants: [@misshie](http://github.com/misshie)
* Human Genetic Variation Database of the Japanese 1200 exome dataset at http://www.genome.med.kyoto-u.ac.jp/SnpDB/
* Original data uses the hg19 coordination

## Protocol
1. HGVD was converted into a VCF file. See https://github.com/misshie/hgvd2annovar
2. Use CrossMap at http://crossmap.sourceforge.net/ to perform automatic liftover
  1. worked well. 1000 in 478k entries were unmapped.
  2. In SNV sites (total 468,025), REF sequences in 5 sites are discordant to hg38.
 