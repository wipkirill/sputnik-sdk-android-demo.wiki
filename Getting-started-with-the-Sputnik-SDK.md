## What is Sputnik SDK?
The SDK provides you with a set of tools for creating location-aware applications on desktop and mobile. A developer can easily introduce such features as search, routing, geocoding and tile rendering(offline) by taking advantage of OSM data(c). Usually working with raw OSM extracts brings lots of problems and technical puzzles. Our SDK address many of this questions in order to use the data painless and provide best API for a developer. The OSM format requires a multi-step approach to crunch only valid and consistent data. We have developed an OSM parser for this task. It processes a given PBF file and saves OSM data in a portable format to a single file. Our second component, a server is responsible for retrieving data out of this file by HTTP protocol. Your app can communicate with an instance of the Server on desktop or mobile using an easy GET commands with few arguments. The SDK includes both Server and OSM Parser tools. For testing purposes the Server has a web interface for browsing offline map files and debug queries.

Third important part of the SDK is a mobile library. All of the features you see on desktop are available on Android devices. You simply add a dependency which has Java and native libs. To have a complete solution we wrote a MapView component for mobile. It allows you to use some predefined online tile sources(OSM, Bing etc.) plus a possibility to add a custom one. You may also utilize the SDK for rendering tiles offline. Imagine, no need to be always online for you user, no subscriptions to major map providers and limited plans on loading tiles. Search API is also offline, just add a map file produced by the OSM Parser to your application resources.

## Getting started with the OSM Parser

### Get an OSM extract(PBF file)
Use your favorite OSM extracts website to get a PBF file for parsing. Don't load a big one, in the demo mode the OSM Parser processes files not larger than 20MB.

### Working with the OSM Parser
1. Download a copy of the SDK from the website.
2. Extract the archive to a folder on desktop. Lets call it SPUTNIK_SDK_HOME to refer later.
3. `export PATH=$PATH:<SPUTNIK_SDK_HOME>/bin` to call the OSM Parser from anywhere.

In this guide we recommend you to work in the SDK bin directory.
```bash
cd <SPUTNIK_SDK_HOME>/bin
./parser.sh --help
```
The code above should output a help message like this:
```bash
./parser.sh --help
Usage: parser.sh INPUT_FILENAME OUTPUT_FILENAME [OPTIONS]
INPUT_FILENAME is the name of an OpenStreetMap(c) PBF file. A new SQLite database is created
in OUTPUT_FILENAME. Use --help for details
Allowed options:
  --input arg           INPUT is the name of an OpenStreetMap(c) PBF file
  --output arg          A new SQLite database is created in OUTPUT
  --area-name arg       human-friendly and recognizable name of area
                        represented by this map file, i.e Prague, Berlin etc
  --country-codes arg   international country code(s) of the INPUT_FILENAME
                        region separated by commas, i.e  RU,BY or DE,FR
  --comment arg         put here any machine or human readable notes to be
                        included in map meta data
  --routing             write routing information, without turn restrictions
  --pedestrian          pedestrian edge filter (only pedestrian edges to be
                        parsed)
  --highway             highway edge filter (only highway edges to be parsed)
  --search              export information needed for searching osm objects
  --turn-restrictions   this option is only valid with routing enabled. it
                        forces to create edges that obey turn restrictions
  --tiles               dump information needed for rendering map tiles
  --address-decoder     preprocess addresses of object in order to give
                        approximate addresses and autocompletion when giving
                        partial addresses
  --gtfs                incubating public transport information/routing
  --debug               increase logging level
  --version             parser version
  --help                print this message
```

The most important args here are INPUT_FILENAME and OUTPUT_FILENAME. As the names suggest, the first is your input PBF file and the second is the name of parser's output file where the actual processed data going to be stored. Assuming you have a PBF file named area.pbf run the following command:

```bash
./parser.sh area.pbf area_output --tiles --routing --search --turn-restrictions --address-decoder --highway --debug
```

The args above state that area_output file will have the following features:
* Tile data for on-device rendering(--tiles). It means a map can be drown on all zoom levels.
* The file will have routing data for car navigation(--routing). Plus turn restrictions are obeyed.
* Fulltext search info is stored(--search).
* With --address-decoder includes geocoding data to the output.

Now we will use the area_output file to run the Server and test the features

## Getting started with the Server
Simply type:
```bash
cd <SPUTNIK_SDK_HOME>/bin
./server.sh 8080
```
