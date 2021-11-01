
# MeSH

## SPARQL for SPARQList API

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

SELECT
    (?TreeNumber AS ?category)
    (?descriptor_label AS ?label)
    (COUNT(DISTINCT ?Descriptor) AS ?count)
FROM <http://rdf.integbio.jp/dataset/togosite/mesh>
WHERE {
    ?Descriptor a meshv:TopicalDescriptor ;
        meshv:treeNumber/meshv:parentTreeNumber* ?TreeNumber ;
    MINUS {
        ?TreeNumber meshv:parentTreeNumber ?parent .
    }
    ?TreeNumber a meshv:TreeNumber ;
        ^meshv:treeNumber/rdfs:label ?descriptor_label .
    FILTER (contains(str(?TreeNumber), "mesh/C"))
    FILTER (lang(?descriptor_label) = "en")
}
ORDER BY DESC(?count)
```

あと、中間階層の ID を受け取って集計するなど要改訂

## SPARQL for TogoDX dump

```
# Endpoint: https://integbio.jp/togosite/sparql
# Description: SPARQL for https://togodx.integbio.jp/sparqlist/disease_diseases_mesh

PREFIX meshv: <http://id.nlm.nih.gov/mesh/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT
    (?Descriptor AS ?mesh_id)　　　　　　　　　　　　　　　　　　　　　　　　　　　　　 # 本人
    (?descriptor_label AS ?mesh_label)　　　　　　　　　　　　# ラベル
    (?parentDescriptor AS ?parent_mesh_id)  # 親
    (SAMPLE(?child) AS ?tree_child)         # leafフラグ
FROM <http://rdf.integbio.jp/dataset/togosite/mesh>
WHERE {
    ?Descriptor a meshv:TopicalDescriptor ;
        meshv:treeNumber ?TreeNumber ;
        rdfs:label ?descriptor_label .
    ?TreeNumber a meshv:TreeNumber .
    OPTIONAL {
        ?TreeNumber meshv:parentTreeNumber ?parent .
        ?parentDescriptor meshv:treeNumber ?parent .
    }
    OPTIONAL {
        ?child meshv:parentTreeNumber ?TreeNumber.
    }
    FILTER (contains(str(?TreeNumber), "mesh/C"))
    FILTER (lang(?descriptor_label) = "en")
}
GROUP BY ?Descriptor ?descriptor_label ?parentDescriptor
```

このあと JS で

```
      leaf: (d.tree_child == undefined ? true : false),
      parent: (d.parent_mesh_id == undefined ? "root" :  d.parent_mesh_id.value.replace(idPrefix, ""))
```

のような処理をしているけど SPARQL だけで leaf を boolean に、parent が空なら root を補完できるとよい（宿題）。

# PubChem assay

```
# Endpoint: https://integbio.jp/rdf/ncbi/sparql
PREFIX bao: <http://www.bioassayontology.org/bao#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>

SELECT DISTINCT ?PubChemEndpointClass # ?PubChemEndpoint ?value ?unit
FROM <http://rdf.integbio.jp/dataset/pubchem>
WHERE {
  ?PubChemBioAssay a bao:BAO_0000015 ;
    bao:BAO_0000209 / obo:OBI_0000299 ?PubChemEndpoint .
  ?PubChemEndpoint a ?PubChemEndpointClass ;
    sio:has-value ?value ;
    sio:has-unit ?unit .
}
LIMIT 200
```

```
PubChemEndpointClass
bao:BAO_0000034
bao:BAO_0000186
bao:BAO_0000187
bao:BAO_0000188
bao:BAO_0000189
bao:BAO_0000190
bao:BAO_0000192
bao:BAO_0000194
bao:BAO_0000477
bao:BAO_0002117
bao:BAO_0002144
bao:BAO_0002145
bao:BAO_0002146
bao:BAO_0002162
bao:BAO_0002862
bao:BAO_0002877
bao:BAO_0002878
bao:BAO_0002879
bao:BAO_0002880
bao:BAO_0002881
bao:BAO_0002882
bao:BAO_0002883
bao:BAO_0002884
bao:BAO_0002886
bao:BAO_0002887
bao:BAO_0003036
```
