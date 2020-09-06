The status endpoint is located https://dndata-production.herokuapp.com/status/[GAME], and takes one path parameter as input, which is the game. For Pathfinder 2nd Edition, the endpoint is https://dndata-production.herokuapp.com/status/PF2.

Since the webapp runs on a free heroku instance, it might be inactive after a period without requests. If so, it will take about 20-30 seconds to spin up. Keep this possible time in mind when querying this endpoint.

## Endpoint ##

The endpoint returns an object with two properties: books and collections. Each of these properties is an array published-data objects. 

A published data object contains the following properties:

* game: (String), the game this data belongs to. For example "PF2".
* name: (String), the name of this data. Could be the name of a book, or the name of the data collection. For example "core-rulebook" or "spell".
* revision: (int), the version of this data. Incremented by 1 every time this data is (re)published.
* publishedData: (String), yyyy-mm-dd hh:MM:ss timestamp of when this was published
* archiveLocation: (String), url of the location where the zipfile containing this data can be found
* updateMessage: (String), info message about the changes in the most recent update

Example

```
{
	"game": "PF2",
	"name": "feat",
	"revision": 18,
	"publishedDate": "2020-09-06 17:15:46",
	"archiveLocation": "http://dndata.mindsoup.net/dndata/pf2/feat.18.zip",
	"updateMessage": "Pathfinder Adventure Path #151: The Show Must Go On: republish spells and feats"
}
```

Each object in the books array is a book that is currently published. Inside its archive is a JSON file by the same name as the archive. That file contains all currently published game objects (spells, feats, etc) from that book.

Each object in the collections array is a collection of all objects of a specific type (across all books), as well as one "all" collection containing all objects from all books. The name of collection indicates what type of objects it contains ("spell", "feat", etc). Each archive contains a JSON file by the same name as the published-data object ("spell.json", "all.json", etc), containing all objects of this type. These archives are automatically updated if book content is published that matches the archive's type.

Each archive also contains a legal.txt file for copyright acknowledgments etc.

## JSON file contents ##

Each JSON file contains an object that is a map where the keys are the type of objects ("SPELL", "FEAT", etc) and the value is an array of all objects of that type within the collection. This is guaranteed to be valid JSON.

These files always contain all relevant data, not just the changes. There are no delta files available.

## Auto updaters ##

You can build an auto updater to automatically check for and import updated data. For example, if your product is a spellbook app, your updater can periodically check if the version of the "spell" published-data object in the collections array has increased from the last time it ran. If so, it can download the archive, extract the JSON file, read its contents and import the data into your own system.

We ask that you do not check more frequently than once a day.

