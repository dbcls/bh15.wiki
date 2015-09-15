[BH15 wiki top](https://github.com/dbcls/bh15/wiki)

[Back to Genomics page](https://github.com/dbcls/bh15/wiki/Genomics)

## Summary

This webpage describes the tests performed with the transformed datasets.

The aim of the tests is to show the interoperability between different data sources, and also between different data structures ("flat" ortholog grouping and hierarchical ortholog grouping) for orthology.

Hierarchical ortholog grouping considered:

![hoge](http://mbgd.genome.ad.jp/sparql/docs/tree2.png)

* Y1 and Z1 is orthologous to X1
* X2 and Y2 is paralogous to X1

## Day 2
We have been able to transform orthology content from OrthoXML to RDF.

### Dataset used
* Inparanoid
* OMA

### Target species
* _Homo sapiens_
* _Mus musculus_

### Results
* [Queries and results](http://mbgd.genome.ad.jp/sparql/example.php?category=oo)

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX void: <http://rdfs.org/ns/void#>
PREFIX orthology: <http://miuras.inf.um.es/ontologies/orthology.owl#>

SELECT DISTINCT (STR(?id1) AS ?id1) ?label1 (STR(?id2) AS ?id2) ?label2 ?resource WHERE{
    ?common_ancestor rdf:type/rdfs:subClassOf* orthology:OrthologsCluster.
    ?common_ancestor orthology:hasHomologous ?cluster_gene1.
    ?common_ancestor orthology:hasHomologous ?cluster_gene2.
    ?common_ancestor void:inDataset ?dataset.
    ?dataset orthology:hasSource ?resource.
    ?cluster_gene1 orthology:hasHomologous* ?gene1.
    ?cluster_gene2 orthology:hasHomologous* ?gene2.
    ?gene1 rdf:type orthology:OrthologyGene.
    ?gene2 rdf:type orthology:OrthologyGene.
    ?gene1 obo:RO_0002162 ?specie1.
    ?gene2 obo:RO_0002162 ?specie2.
    ?gene1 orthology:identifier ?id1.
    ?gene2 orthology:identifier ?id2.
    ?specie1 rdfs:label ?label1.
    ?specie2 rdfs:label ?label2.
    FILTER(?cluster_gene1 != ?cluster_gene2 && ?specie1 != ?specie2 && regex(?label1,'Homo sapiens') && regex(?label2,'Mus musculus')).
}
```

```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX void: <http://rdfs.org/ns/void#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX orthology: <http://miuras.inf.um.es/ontologies/orthology.owl#>

SELECT DISTINCT (STR(?id1) AS ?id1) ?label1 (STR(?id2) AS ?id2) ?label2 ?resource WHERE{
    ?common_ancestor rdf:type/rdfs:subClassOf* orthology:OrthologsCluster.
    ?common_ancestor orthology:hasHomologous ?cluster_gene1.
    ?common_ancestor orthology:hasHomologous ?cluster_gene2.
    ?common_ancestor void:inDataset ?dataset.
    ?dataset orthology:hasSource ?resource.
    ?cluster_gene1 orthology:hasHomologous* ?gene1.
    ?cluster_gene2 orthology:hasHomologous* ?gene2.
    ?gene1 rdf:type orthology:OrthologyGene.
    ?gene2 rdf:type orthology:OrthologyGene.
    ?gene1 obo:RO_0002162 ?specie1.
    ?gene2 obo:RO_0002162 ?specie2.
    ?gene1 orthology:identifier ?id1.
    ?gene2 orthology:identifier ?id2.
    ?specie1 rdfs:label ?label1.
    ?specie2 rdfs:label ?label2.
    FILTER(?cluster_gene1 != ?cluster_gene2 && ?specie1 != ?specie2 && regex(?label1,'Homo sapiens') && regex(?label2,'Mus musculus') && regex(?id1,'OR2AG1')).
}
```