Json schema

```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "Template data",
  "description": "Data from the RDF resource for the template",
  "type": "object",
  "properties": {
    "cachedLabel": {
      "description": "Label for the RDF resource",
      "type": "string"
    },
    "rdfType": {
      "description": "RDF type URI",
      "type": "string"
    },
    "rdfTypeLabel": {
      "type": "string"
    },
    "subjects": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "property": {

          },
          "values": {

          }
        }
      }
    },
    "predicates": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "property": {

          },
          "values": {
            
          }
        }
      }
    }
  }
}
```
