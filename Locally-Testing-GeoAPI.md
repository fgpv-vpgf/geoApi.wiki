When we were using `gulp` as a build tool, our test files were html files and would simply reference a compiled version of the library.

Now that we are migrating to `webpack`, the process is a bit more involved.

# How to make a test file

* Create a javascript file to contain the test
* At the top of the file, have the line `import geoapi from '../src/index';`. The path should be relative from the current file to the `index.js` file in the `src` folder.
* The javascript file will work in concert with the file [samples\blank.html](https://github.com/fgpv-vpgf/fgpv-vpgf/blob/develop/src/content/samples/blank.tpl) in the viewer.
* You can add html content to the testing instance of `blank.html` by using jquery to insert stuff (e.g. `$('head').append()` and `$('body').append()`
* Put your test javascript in the `then()` function of the `geoapi` module loader.

Basic sample of a test file to illustrate the above:

```
import geoapi from '../src/index';

$('head').append('<link rel="stylesheet" href="http://js.arcgis.com/3.14/esri/css/esri.css" type="text/css" />');

$('body').append(`
    <div id="map" style="height: 700px; width: 900px; margin: 0; overflow: hidden;"></div>
`);

geoapi('http://js.arcgis.com/3.14/', window).then(function (api) {
    // test logic

    api.debug(true);
    var layerRec = api.layer.createDynamicRecord(getConfig());
    var proxy = layerRec.getProxy();

    var eb = api.esriBundle();
    var map = new eb.Map(document.getElementById('map'), { basemap: 'topo', zoom: 7, center: [-110, 55] });
    map.addLayer(layerRec._layer);
    console.log('inspect proxy', proxy);
    console.log('inspect map', map);
});
```

# How to run a test file

* Temporarily change the `package.json` file in geoApi. Give the `main` property a new value of the path to your test file (e.g. `test/my-test.js`).
	* Remember to change this back before pushing your work to the main repo.
* Open a console for the viewer (not the geoApi library). Run `npm run serve -- --env.geoLocal`
	* If your geoApi git repo is not in an adjacent folder to your viewer, or not named `geoApi`, then use `npm run serve -- --env.geoLocal="absolute/path/to/geoApi"`
* Once webpack has finished and the test server is running, browse to `http://localhost:6001/samples/blank.html` and have fun testing.
* Note that currently you will see an Uncaught error about geoApi not being a function. You can ignore this.
* If you encounter the error `Error: Couldn't find preset "es2015" relative to directory`, you need to execute `npm install` in your geoApi folder.