In the next months we will be **rewriting Wesby from scratch**. The planned new features for Wesby 2.0 are the following:

* **Internationalisation:** language selection and support for RDF language tags.
* **Banana-RDF:** the new version will use Banana-RDF instead of Jena.
* **Admin panel and editing:** ability to edit the RDF resources by the site admins.
* **LDP:** it will implement the Linked Data Protocol.
* **[SHACL](http://w3c.github.io/data-shapes/data-shapes-primer/) support:** template binding using SHACL shapes.
* **Search engine:** ability to search within the dataset.
* (Maybe) Linked Data Fragments support.

**Wesby** is a **linked data browser** that can be connected to any **SPARQL endpoint**. It offers content-negotiation and a _Logic-less_ template engine to make your own user interfaces for each RDF resource, so you can turn the raw data into visual information. It is implemented as a Play! Framework application and can live in a separate server from your RDF datasets.
