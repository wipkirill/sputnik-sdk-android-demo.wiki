##Important info about search results

Typically we obtain a list of search results ```List<SearchResult> list``` from a call to ```SearchQuery.find()```. Each element of this list has the following OSM data:
* A valid OSM id, i.e 276173134
* Coordinates
* Tags of the object, i.e: 

```
"tags": {
 	"addr:city": "saarbrücken",
 	"addr:postcode": "66111",
 	"addr:street": "bahnhofstraße",
 	"amenity": "bank",
 	"name": "targobank",
 	"osmtype": "node"
} 
```
Please note, that ```osmtype``` tag can have the following values: ```node```, ```way```, ```rel```(coming soon).
One can always validate this data on the OSM website by substituting ```id``` and ```osmtype``` to URL www.openstreetmap.org/browse/osmtype/id

##Obtaining a query object
Provide a map name from ```Sputnik.listMaps``` in order to initialize a search query:
```java
SearchQuery q = Sputnik.getSearchQuery(mapName);
```

##Adding a query string
```java
String term = searchTermTF_.getText().toString()
q.searchTerm(term);
```
##Specify tags
Sputnik library format is comatible with [OSM map features specification](http://wiki.openstreetmap.org/wiki/Map_Features). To query objects with a specific tag:
```java
q.addTag("shop");
q.addTag("leisure");
```

##Add tags with values
```java
q.addTagVal("shop", "supermarket");
q.addTagVal("amenity", "supermarket");
```

##Search in proximity of a point
```java
q.near(new LatLon(49.8, 7.56));
```
##Search among given OSM ids
If you want to get information only for some OSM ids, provide a list of ids in the following form:
* For an OSM node pass string "n" + ```OSM node id```
* For an OSM way id pass string "w" + ```OSM way id```

For example:
```java
q.setIds({"w40506536","w50029776",...,"n59147369"})
```

##Limits and offsets
Use ```q.limit``` and ```q.offset``` to set this up.

###Localization of OSM tags