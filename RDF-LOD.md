# RDF / LOD (data)
Standardization of RDF data, metadata, ontologies and provenance

* Provenance vocabularies (Arto Bendiken, S Kawashima, T Katayama)
* [Making existing data available from SPARQL](https://github.com/dbcls/bh15/wiki/Making-existing-data-available-from-SPARQL) (Jerven Bolleman, Arto Bendiken, Shin Kawano, Kieron Taylor, Joe Miyamoto, Raoul)
  * VCF file as SPARQL database
    * [sample vcf file](http://data.dbcls.jp/~kawano/BH15/vcf/)
  * On the demand/fly conversion into triples - without conversion (look at bgzf & tabix for indexed access to vcf)
  * Gene Expression Analyses/generic datasets
  * SPARQL endpoint for Tara Ocean data, link to MicrobeDB
* Create a Phenotype RDF data (mouse, rat, cell) (T,Takatsuki, interested: S Kawashima, R Vos, Rob H, S.Kumagai) [why not use Bio2RDF?]
* FAIR - Findable Accessible Interoperable Reusable Data (MarkW and MichelD - group leads)
  * FAIR Principles - revisited (http://datafairport.org ; https://www.force11.org/group/fairgroup/fairprinciples)  (MarkW, MarkT, MichelD, interested: Erick, Nick) (potential new document describing the principles https://docs.google.com/document/d/1XEW76g3cLqOBmgQZGZOxWB0I1rwQrJSixpWL4UallTc/edit)
  * Server and Client for Triple Pattern Fragments (in Perl + other languages)  (MarkW) (http://www.hydra-cg.com/spec/latest/triple-pattern-fragments/) - a way to expose non-RDF data sources as triples; a way to push SPARQL query resolution to the client, rather than the server. (Client-side algorithm here:  http://ceur-ws.org/Vol-1272/paper_10.pdf)
* NBDC RDF portal [Akio, Shuichi, Toshiaki]
* NBDC NikkajiRDF [Tatsuya]

# Day 1

## FAIR

Participants: Michel Dumontier, Mark Wilkinson, Mark Thompson, Nick Juty

Progress: 
* Discussed and refined all FAIR principles. see [document](https://docs.google.com/document/d/1XEW76g3cLqOBmgQZGZOxWB0I1rwQrJSixpWL4UallTc/edit?usp=sharing)

Next steps:
* replace data with meta(data), metadata, or data
* compare to published [FAIR principles](https://www.force11.org/group/fairgroup/fairprinciples)
* initiate discussion with FAIR principles stewards and Barend Mons


# Day 2

## FAIR

Progress: 
* Prepared a complete first draft of the FAIR principles. see [document](https://docs.google.com/document/d/1XEW76g3cLqOBmgQZGZOxWB0I1rwQrJSixpWL4UallTc/edit?usp=sharing)

Next steps:
* continue discussions with FAIR principles stewards and Barend Mons


## Server and Client for Triple Pattern Fragments (Perl) - Mark

Progress:
* discussions with Ruben Verborgh, Kjetil Kjernsmo, and Patrick Hochstenbach regarding what has already been done, and what needs to be done.
* Client-side has a reasonably good implementation
* Server-side depends on pre-existing Triplestore.  My use-case presumes that we start from something other than a triplestore
* Advised to extend RDF::Trine::Store with a new type (e.g. CSV) and implement the get_statements method to dynamically generate triples.
* PROBLEM:  the "smart" way to do this would be to use a tool like Tarql, however Tarql currently wont build via maven :-P
* hacking a custom "solution" for the moment