This document will act as a lab notebook for the development of Wesby.

***

## 2015/05/07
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
