Wesby will allow users to associate templates to different RDF shapes. RDF shapes will be defined using simplified ShEx expressions. 

Example:

```turtle
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xs:    <http://www.w3.org/2001/XMLSchema#>
prefix qb:    <http://purl.org/linked-data/cube#>
prefix :      <http://example.org/>

start = <Country>

<Country> {
 rdf:type :Country ,
 rdfs:label xs:string, 
 qb:observation @<observation>*
} 

<Observation> {
 rdf:type qb:Observation, 
 :value xs:decimal
}

<h1>Country: {{rdfs:label}}</h1>
<ul>
<li>value: {{#qb:observation}}{{:value}}{{/qb:observation}}
</ul>
```

If the RDF Graph has the values:

```turtle
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xs:    <http://www.w3.org/2001/XMLSchema#>
prefix qb:    <http://purl.org/linked-data/cube#>
prefix :      <http://example.org/>

:ESP a :Country ;
     rdfs:label "Spain" ;
     qb:observation :ob1, :obs2 .

:obs1 a qb:Observation, :value 12 .

:obs2 a qb:Observation, :value 43 .
```

The output should be:

```html
<h1>Country: Spain</h1>
<ul>
<li>value: 12</li>
<li>value: 43</li>
</ul>
```


