You have probably noted that most of the time that we browse a Linked Data website it just shows a list of properties associated to each resource, but it offers little meaningful information. To fix this, Wesby lets you bind each rdf:type to a custom template, allowing you to add graphics, images, tables or any other visual representation to your templates, turning your raw data into useful information. 

This templates are built with **HTML**, **CSS** and **Mustache**, so that you don't need to implement any business logic to get them working. They are generated client-side, so that you can add new templates without recompiling your application. 

To better comprehend how this templates work we'll show you some examples:

Suppose that your RDF model represents an index of molecules linked to their discoverer and these to their country of origin. You could use three different classes to model these resources so that some of the triples could look like these:

```
ex:Caffeine rdf:type ex:Molecule
ex:Friedlieb rdf:type ex:Scientist
ex:Germany rdf:type ex:Country
```

As you can see, we have the classes `ex:Scientist`, `ex:Country` and `ex:molecule` to model our index. By default, this resources are shown like a table of properties associated to their values, kind of like Pubby and Elda do. However, you can bind this classes in the file `template-mapping.json`, this file is located in the folder `public/templates`.



