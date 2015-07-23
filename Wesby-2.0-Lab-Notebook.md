This document will act as a lab notebook for the development of Wesby.

***
## 2015/23/07
In the past few days I added more serialising formats. Now I'm adding basic support for LDPC resources (containers).

## 2015/20/07
Wesby will try to comply, to the extent possible, with the LDP specification. To achieve this, I added the official W3C LDP test suite to the project and will gradually implement the different tests. My goal is not to make a perfect implementation of the LDP but I will try to stick to the standards.

## 2015/15/07
The query engine will have methods that query the SPARQL endpoint and return the results as Rdf#Solutions or Rdf#Graph. Later, this solutions will be rendered in the suitable format for the requested MIME type. Today, I added a plain text renderer and modified the select queries.

## 2015/14/07
I added an early prototype of text/plain dereferencing.

## 2015/07/07
### Reminder on running the Fuseki test server
    cd fuseki
    fuseki-server --update --loc=ds /ds

## 2015/07/07
I'm evaluating if Wesby should implement the Linked Data Platform. It makes sense since Wesby works on RDF resources (it always retrieves the HTML representation of an RDF resource). Furthermore, one of the goals for version 2.0 is the ability to edit this resources from within the browser. This could be achieved using using HTTP methods like the LDP specification describes.

## 2015/07/06
I created a docs branch for Read The Docs documentation.

## 2015/05/06
Travis is working again.
I added a simple QueryEngine to test Banana-RDF. It's working. 

## 2015/04/06 I18n and dereferencing
The new system will have i18n, so I created a few messages files and set up i18n in the project. It is working fine.
I also rethought the URI dereferencing strategy followed in 1.0. The old system used URIs did dereferencing like this: 
> http://example.org/resource/subject --303--> 

> http://example.org/resource/subject?format=html

The new system will do it like this:
> http://example.org/resource/subject --303--> 

> http://example.org/resource/subject.html

The rationale behind this is based in the _Cool URIs_ guidelines described [here](http://linkeddatabook.com/editions/1.0/#htoc38).

### Tasks done:
* Add i18n
* Add routes for the new dereferencing

### Problems:
Turns out Travis is not working...

## 2015/03/06 Fresh start
In the next months I will rewrite Wesby from scratch. 

The new system will be written in Play Framework 2.4.0, with Banana-RDF.
### Tasks done:
* Cean up of the old repository (old branches etc.)
* New 2.0 branch.
* Project created.
* Add Travis.