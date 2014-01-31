## Generating HTML from RDF shapes

Wesby will allow users to associate templates to different RDF shapes. 
RDF shapes will be defined using simplified ShEx expressions. 

Example:

```turtle
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xs:    <http://www.w3.org/2001/XMLSchema#>
prefix qb:    <http://purl.org/linked-data/cube#>
prefix ex:    <http://example.org/>

start = <Country>

<Country> {
 rdf:type       ex:Country ,
 rdfs:label     xs:string, 
 qb:observation @<observation>*
} 

<Observation> {
 rdf:type qb:Observation, 
 ex:value xs:decimal
}

<h1>Country: {{rdfs:label}}</h1>
<ul>
<li>value: {{#qb:observation}}{{wi:value}}{{/qb:observation}}
</ul>
```

If the RDF Graph has the values:

```turtle
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xs:    <http://www.w3.org/2001/XMLSchema#>
prefix qb:    <http://purl.org/linked-data/cube#>
prefix ex:      <http://example.org/>

ex:ESP a ex:Country ;
     rdfs:label "Spain" ;
     qb:observation ex:ob1, ex:obs2 .

ex:obs1 a qb:Observation, ex:value 12 .
ex:obs2 a qb:Observation, ex:value 43 .
```

The generated HTML output will be:

```html
<h1>Country: Spain</h1>
<ul>
<li>value: 12</li>
<li>value: 43</li>
</ul>
```

## Generating JSON

A similar example can be used to generate JSON output. For example:

```
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xs:    <http://www.w3.org/2001/XMLSchema#>
prefix qb:    <http://purl.org/linked-data/cube#>
prefix wi:      <http://example.org/>

start = <Country>

<Country> {
 rdf:type wi:Country ,
 rdfs:label xs:string, 
 qb:observation @<observation>*
} 

<Observation> {
 rdf:type qb:Observation, 
 wi:value xs:decimal
}

{ "country": "{{rdfs:label}}" },
  "observations": [
    {{#qb:observation}} {"value": {{ex:value}} } {{/qb:observation}} 
   ]
}
```

Now, the output could be:

```javascript
{ "country": "Spain",
  "observations": [ 
     {"value": 12 },
     {"value": 43 }
   ]
}
```
