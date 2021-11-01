

```sh
rdf-config --config config/mesh --sparql togodx:integbio
```

```
# Endpoint: https://integbio.jp/togosite/sparql
# Description: SPARQL for https://integbio.jp/togosite/sparqlist/disease_diseases_mesh

PREFIX meshv: <http://id.nlm.nih.gov/mesh/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?Descriptor ?TreeNumber ?descriptor_label
FROM <http://rdf.integbio.jp/dataset/togosite/mesh>
WHERE {
    ?Descriptor a meshv:TopicalDescriptor ;
        meshv:treeNumber ?TreeNumber ;
        rdfs:label ?descriptor_label .
    ?TreeNumber a meshv:TreeNumber .
}
LIMIT 100
```

↓

```
PREFIX meshv: <http://id.nlm.nih.gov/mesh/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

#SELECT (?Descriptor AS ?mesh) (?TreeNumber AS ?category) (?descriptor_label AS ?label) (COUNT(DISTINCT ?Descriptor) AS ?count)
SELECT (?TreeNumber AS ?category) (?descriptor_label AS ?label) (COUNT(DISTINCT ?Descriptor) AS ?count)
FROM <http://rdf.integbio.jp/dataset/togosite/mesh>
WHERE {
    ?Descriptor a meshv:TopicalDescriptor ;
#        meshv:treeNumber ?TreeNumber ;
        meshv:treeNumber/meshv:parentTreeNumber* ?TreeNumber ;
        rdfs:label ?descriptor_label .
    ?TreeNumber a meshv:TreeNumber .
    MINUS {
        ?TreeNumber meshv:parentTreeNumber ?parent .
    }
    FILTER (CONTAINS(STR(?TreeNumber),"mesh/C"))
    FILTER(lang(?descriptor_label) = "en")
}
ORDER BY DESC(?count)
LIMIT 100
```

↓

```
PREFIX meshv: <http://id.nlm.nih.gov/mesh/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

#SELECT (?Descriptor AS ?mesh) (?TreeNumber AS ?category) (?descriptor_label AS ?label) (COUNT(DISTINCT ?Descriptor) AS ?count)
SELECT (?TreeNumber AS ?category) (?descriptor_label AS ?label) (COUNT(DISTINCT ?Descriptor) AS ?count)
FROM <http://rdf.integbio.jp/dataset/togosite/mesh>
WHERE {
    ?Descriptor a meshv:TopicalDescriptor ;
        meshv:treeNumber/meshv:parentTreeNumber* ?TreeNumber ;
    ?TreeNumber a meshv:TreeNumber ;
        ^meshv:treeNumber/rdfs:label ?descriptor_label .
    MINUS {
        ?TreeNumber meshv:parentTreeNumber ?parent .
    }
    FILTER (CONTAINS(STR(?TreeNumber),"mesh/C"))
    FILTER(lang(?descriptor_label) = "en")
}
ORDER BY DESC(?count)
LIMIT 100
```