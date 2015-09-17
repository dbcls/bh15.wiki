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

```
jq ".node[]|{(\"<\"+(.id | tostring)+\">\"):{\"rdf:value\":.sequence, \"type\" : \"literal\"}}" xn.json 
```

Then we can use the [jena RIOT](https://jena.apache.org/documentation/io/) to translate this further into any other RDF or pipe it into a database.






