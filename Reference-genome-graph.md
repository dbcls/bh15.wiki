Assume using [VG](https://github.com/ekg/vg) as an input source.

One can generate a test json file in the following manner.

In your git checkout of VG

```
./vg construct -r ./test/small/x.fa -v /test/small/x.vcf.gz > /test/x.vg
./vg view -V ./test/x.vg > ./test/x.json
#then format the json for testing
jq . ./test/x.json > ./test/nx.json 
```

#Idea1: Use jq to format output as [RDF/JSON](http://jena.apache.org/documentation/io/rdf-json.html)

Convert the "Nodes" into simple triples where the nodid is related to the sequence
```
jq ".node[]| \ 
   {(\"<\"+(.id | tostring)+\">\"):{\"rdf:value\":.sequence, \"type\" : \"literal\"}}" \ 
   xn.json 
```

Convert the existing edges into a more triples just stating a node is before another node.
```
jq ".edge[]| \
  {(\"<\"+(.from | tostring)+\">\"):{\":before\":(\"<\"+(.to |tostring)+\">\"), \"type\" : \"uri\"}}" \
  xn.json 
```

Then we should be able to use the [jena RIOT](https://jena.apache.org/documentation/io/) to translate this further into any other RDF or pipe it into a database.






