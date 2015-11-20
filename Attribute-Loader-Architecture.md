Attribute Loader Architecture

Attribute Loader section handles the downloading, transformation (if required), and packaging of attribute data for a layer.

We will support ESRI [Feature Layers](https://developers.arcgis.com/javascript/jsapi/featurelayer-amd.html) and ESRI [Dynamic Map Service Layers](https://developers.arcgis.com/javascript/jsapi/arcgisdynamicmapservicelayer-amd.html).  **TODO** add more layers as support becomes available.

Function input parameters (names, order, and format TBD)

* Layer Object.  Current implementation will be an object that inherits from ESRI's base [Layer](https://developers.arcgis.com/javascript/jsapi/layer-amd.html) class.

Output will be a promise (verify) that returns a set of attribute data when fulfilled.

If a Feature Layer is passed in, the result will be a data set of attributes for that layer.  If a Dynamic Map Service Layer is passed in, a group of data sets for each leaf layer will be returned. Other layer types will return an error until support is written.

The data set will be a JSON object that is keyed by object-id, with the attribute dictionary as the value.

The group object for Dynamic Map Service Layers will be keyed by layer index, with the value being the data set for that layer. **TODO** revisit after development.

Data should be fetched from REST endpoints, going in batches that do not exceed the service's maximum record count.

_Optional Logic_: It has been noticed that getting large datasets from map services can be a slow process (the example used was 25,000 features with 27 attributes, one being a large text field).  Further research showed that if the attributes are put in a JSON file, the download & grid load is much quicker (in the same example, the difference was 1 minute vs 1 second).  It would be a nice enhancement to support this as an alternative means to download attributes.  A layer could have an optional config element specifying the JSON attribute file URL, and the attribute loader would target that if the config element exists.  This approach would only work for pre-defined maps; layers added on the fly by users would likely not have the option to specify and additional file path for attributes.

_Optional Logic_: if a Feature Layer is in Snapshot mode and has it's attributes downloaded (as would be the case for file-based layers), an attempt to just extract the data from the layer should be made.  Remember that a server-based layer in Snapshot mode may not have all the attributes downloaded if the feature count exceeds the service's max feature count.  Also note that often a Feature Layer from the server may also only load object ID or minimal attribute sets, so the service definition may need to be compared to the current client side attribute set.

_Optional Logic_: implement a paging approach to handle massive data sets. Track what has been downloaded, what has not, and have an option to download a subset of attributes. Requires some more thinking, most likely.