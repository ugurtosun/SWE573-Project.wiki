## Wikidata Study Notes

Wikidata is a giant database and knowledge graph that anyone can edit. This is a free and open knowledge base that can be read and edited by both humans and machines (eg. bots). 

The Wikidata repository consists mainly of items, each one having a label, a description and any number of aliases. For every item, we can specify several property such as;

* Educated at -->
* Being in -->
* Kind of -->
* Population -->
* Geolocation -->

All in all, items and their data are interconnected. According to main page documentation of Wikidata, there are several ways to access Wikidata such as built-in tools, external tools or programming interfaces. In the direction of this reseach, I examined the Wikidata API with using their Sandbox interface. 

I tried to get simple information Berlin with using Wikidata API.

The request includes this parameter in get request.
```
{
	"action": "wbgetentities",
	"format": "json",
	"sites": "enwiki",
	"titles": "Berlin",
	"props": "descriptions",
	"languages": "en"
}
```

The result is;

```
{
    "entities": {
        "Q64": {
            "type": "item",
            "id": "Q64",
            "descriptions": {
                "en": {
                    "language": "en",
                    "value": "federal state, capital and largest city of Germany"
                }
            }
        }
    },
    "success": 1
}
```





Also, Wikidata supports a query service (SPARQL) like a relational database server. This query shown in below is a simple example of SPARQL for gettin number of humans in Wikidata.

```
SELECT (COUNT(*) AS ?count)
WHERE {
  ?item wdt:P31 wd:Q5 .
}
```


  