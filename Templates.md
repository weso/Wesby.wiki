## Template binding
You have probably noted that most of the time that we browse a Linked Data website it just shows a list of properties associated to each resource, but it offers little meaningful information. To fix this, Wesby lets you bind each rdf:type to a custom template, allowing you to add graphics, images, tables or any other visual representation to your templates, turning your raw data into useful information. 

To better comprehend how this templates work we'll show you some examples:

Suppose that your RDF model represents an index of molecules linked to their discoverer and these to their country of origin. You could use three different classes to model these resources so that some of the triples could look like these:

```
ex:Caffeine rdf:type ex:Molecule
ex:Friedlieb rdf:type ex:Scientist
ex:Germany rdf:type ex:Country
```

As you can see, we have the classes `ex:Scientist`, `ex:Country` and `ex:molecule` to model our index. By default, this resources are shown like a table of properties associated to their values, kind of like Pubby and Elda do. However, you can bind this classes to templates in the file `template-mapping.json`, this file is located in the folder `public/templates` and has the following format:
###### template-mapping.json
```
{
    "http://example.com/Molecule" : "molecule",
    "http://example.com/Scientist" : "scientist",
    "http://example.com/Country" : "country"
}
```
It just specifies a mapping between the concept URIs and the name of the template. Then you have to put your templates in the folder `public/templates` with the `.mustache` extension, in this case you should create the templates `molecule.mustache`, `scientist.mustache` and `country.mustache`. By default, all the classes that are not mapped in `template-mapping.json` will be mapped to the template `undefined.mustache`, you can base your templates in this one if you like.

This templates only apply to the header and main section of the HTML page, if you want to modify other parts of the page you need to edit the file `main.scala.html`. To change the style of the page just add new CSS files to `public/stylesheets` or modify the included ones.

## Syntax
This templates are built with **HTML**, **CSS** and **[Mustache](http://mustache.github.io/mustache.5.html)**, so that you don't need to implement any business logic to get them working. They are generated client-side, so that you can add new templates without recompiling your application. 

## Access to data
To access the data from the templates Wesby provides a Json web service. You can learn about the data format [here](https://github.com/weso/Wesby/wiki/Json-web-service). This data can be accessed using [Mustache](http://mustache.github.io/mustache.5.html) tags. If you want to access this data with Javascript to make advanced visualizations, you can use the **WESBY** global object. This object stores the following data:

* **WESBY.routes:** routes for the AJAX petitions
* **WESBY.template:** downloaded template
* **WESBY.templateName:** name of the template
* **WESBY.data:** JSON data fron the web service
* **WESBY.partials:** partials

## Partials
Most of the templates you will use, if not all, will probably have some common sections. To prevent code duplication you can use Mustache partials in your templates, nonetheless we have simplified its addition to keep them "Logic-less". Let's see an example:

Suppose we want to make the following Person template more reusable:
###### person.mustache
```
<h1>{{cachedLabel}}</h1>
<h2><a href={{rdfType}}>{{rdfTypeLabel}}</a></h2>

<img src="photo-src" alt="Person photo"/>

<h3>Subjects:</h3>
  {{#subjects}}
    <h4>{{sub}}</h4>
  {{/subjects}}
<h3>Predicates:</h3>
  {{#predicates}}
    <h4>{{pred}}</h4>
  {{/predicates}}
```
We can divide this template in three different parts: header, photo and data-table. The header and data-table will be the reusable parts, so we can make two partials from them. To make it so, we have to first declare the partials in the file `partials.json`, inside the partials folder in `public/templates/`. This file contains just a Json array with the names of the partials:
###### partials.json
```
[
  "header",
  "data-table"
]
```
We can then create the partials in two files:
###### header.mustache
```
<h1>{{cachedLabel}}</h1>
<h2><a href={{rdfType}}>{{rdfTypeLabel}}</a></h2>
```
###### data-table.mustache
```
<h3>Subjects:</h3>
  {{#subjects}}
    <h4>{{sub}}</h4>
  {{/subjects}}
<h3>Predicates:</h3>
  {{#predicates}}
    <h4>{{pred}}</h4>
  {{/predicates}}
```
And we add them to the template like this:
###### person.mustache
```
{{> header}}
<img src="photo-src" alt="Person photo" />
{{> data-table}}
```
As a final note, be careful to **avoid infinite loops** when nesting the partials.