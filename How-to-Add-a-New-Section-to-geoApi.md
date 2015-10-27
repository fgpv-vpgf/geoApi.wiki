If a  new "section" or file containing a specific function set needs to be added to the geoApi, these steps should be followed.

1. A new file should be added in the `src` folder. Pick an appropriate name with a `.js` extension.
2. See the [sample below](#Sample-file) on how to set up the file contents. **TODO** mention any appropriate headers, file styles
3. Add your code!
4. Ensure functions that will be public in the API are written with a wrapper function that will inject the ESRI API bundle and return an object of functions using the bundle.  **TODO** link to architecture doc on the bundle and wrapping functions with it.
5. Ensure the file and/or functions have appropriate documentation so they are reflected in the API Docs
6. Have `index.js` access the file using `let <myNewModule> = require('./<myFileName.js>');`. 
7. Call the new initializer functions in `index.js`, function `initAll` so that the new functions are exposed to geoApi users.

# Sample file
```
/* Appropriate file level comments */
module.exports = function (esriBundle) {
        /* return object for use in index.js  */
        return {
            /* function level comments */
            doSomething: function(options) {          
                //function logic here
                return esriBundle.doSomethingElse(options);
            },
            apiThing: esriBundle.apiThing
        }
    }
}
```