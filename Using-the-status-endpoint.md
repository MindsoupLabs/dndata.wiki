The status endpoint is located https://dndata-production.herokuapp.com/status/[GAME], and takes one path parameter as input, which is the game. For Pathfinder 2nd Edition, the endpoint is https://dndata-production.herokuapp.com/status/PF2.

## Endpoint ##

The endpoint returns an object with two properties: books and collections. Each of these properties is an array published-data objects. 

A published data object contains the following properties:

* game: (String), the game this data belongs to. For example "PF2".
* name: (String), the name of this data. Could be the name of a book, or the name of the data collection. For example "core-rulebook" or "spell".
* revision: (int), the version of this data. Incremented by 1 every time this data is (re)published.
* publishedData: (String), yyyy-mm-dd hh:MM:ss timestamp of when this was published
* archiveLocation: (String), url of the location where the zipfile containing this data can be found
* updateMessage: (String), info message about the changes in the most recent update

Each object in the books array is a book that is currently published. Inside its archive is a JSON file by the same name as the archive. That file contains all currently published game objects (spells, feats, etc) from that book.

Each object in the collections array is a collection of all objects of a specific type (across all books), as well as one "all" collection containing all objects from all books. The name of collection indicates what type of objects it contains ("spell", "feat", etc). Each archive contains a JSON file by the same name as the published-data object ("spell.json", "all.json", etc), containing all objects of this type.

Each archive also contains a legal.txt file for copyright acknowledgments etc.

## JSON file contents ##

Each JSON file contains an object that is a map where the keys are the type of objects ("SPELL", "FEAT", etc) and the value is an array of all objects of that type within the collection. This is guaranteed to be valid JSON.

