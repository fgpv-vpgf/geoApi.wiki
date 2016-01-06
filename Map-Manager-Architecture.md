While generating a map object is generally a one-line process, the Map Manager section aims to help with creating the other visual things that support a map.  These things can include

* Scale Bar
* North Arrow
* Overview Map
* Mouse Co-ordinate Display

The options for what the map will have will be part of the config object.  Map Manager should have a function that takes a [Map](https://developers.arcgis.com/javascript/jsapi/map-amd.html) object and a config snippet, iterates the config snippet, and applies the appropriate things to the map object (e.g. generates a scale bar and applies it to the map).

**TODO** Add links to config structure documentation

We also provide a function that will link any provided event handlers to the Dojo on events for an ESRI map object. Events wrapped include `click`, `extent-change`, `pan-end`, `pan-start`, `update-end`, `update-start`, `zoom-end`, `zoom-start`. See the [[event handlers|Event Handlers]] page for more details

_Note_ we use the name MapManager to avoid confusion, as Map is a very common term in mapping APIs.