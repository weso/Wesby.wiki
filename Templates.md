You have probably noted that most of the time that we browse a Linked Data website it just shows a list of properties associated to each resource, but it offers little meaningful information. To fix this, Wesby lets you bind each rdf:type to a custom template, allowing you to add graphics, images, tables or any other visual representation to your templates, turning your raw data into useful information. 

This templates are built with **HTML**, **CSS** and **Mustache**, so that you don't need to implement any business logic to get them working. They are generated client-side, so that you can add new templates without recompiling your application. 

To better comprehend how this templates work we'll show you some examples:

Suppose that your RDF model represents an index of molecules linked to their discoverer and these to their country of origin. You could use three different classes to model these resources so that some of the triples could look like these:

```
ex:Caffeine rdf:type ex:Molecule
ex:Friedlieb rdf:type ex:Scientist
ex:Germany rdf:type ex:Country
```

As you can see, we have the classes `ex:Scientist`, `ex:Country` and `ex:molecule` to model our index. By default, this resources are shown like a table of properties associated to their values, kind of like Pubby and Elda do. However, you can bind this classes in the file `template-mapping.json`, this file is located in the folder `public/templates` and has the following format:
```
{
    "http://example.com/Concept1" : "concept1",
    "http://example.com/Concept2" : "concept2"
}
```
It just specifies a mapping between the concept URIs and the name of the template. Then you have to put your templates in the folder `public/templates` with the `.mustache` extension, in this case you should create the templates `concept1.mustache` and `concept2.mustache`. By default, all the classes that are not mapped in `template-mapping.json` will be mapped to the template `undefined.mustache`, you can base your templates in this one if you like.

This templates only apply to the header and main section of the HTML page, if you want to modify other parts of the page you need to edit the file `main.scala.html`. To change the style of the page just add new CSS files to `public/stylesheets` or modify the included ones.


