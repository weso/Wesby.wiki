## Generating HTML from RDF shapes

Wesby will allow users to associate templates to different RDF shapes. 

* Using a [Convention over Configuration](http://en.wikipedia.org/wiki/Convention_over_configuration) approach the name of the shape definition will be the same as the name of the HTML templates.
* RDF Shapes will be defined using simplified [ShEx expressions](http://www.w3.org/2001/sw/wiki/ShEx). 
  Using semantic actions, it will be possible to generate JSON from RDF.

* HTML templates will be defined using [Mustache syntax](http://mustache.github.io/)

Example of shape expression which could be defined in a file called `country.shex`:

```turtle
prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix xs:    <http://www.w3.org/2001/XMLSchema#>
prefix qb:    <http://purl.org/linked-data/cube#>
prefix ex:    <http://example.org/>

start = <Country>

<Country> {
 rdf:type       ( ex:Country ) ,
 rdfs:label     xs:string , 
 qb:observation @<observation>* 
} 

<Observation> {
 rdf:type ( qb:Observation ), 
 ex:value xs:integer
}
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

The output could be:

```javascript
{ "country": "Spain",
  "observations": [ 
     {"value": 12 },
     {"value": 43 }
   ]
}
```


Linking that output with a Mustache template in file `country.mustache`:

```HTML
<h1>Country: {{country}}</h1>
<ul>
<li>value: {{#observations}}{{value}}{{/observations}}
</ul>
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

{ "country": "{{rdfs:label}}" },
  "observations": [
    {{#qb:observation}} {"value": {{ex:value}} } {{/qb:observation}} 
   ]
}
```

