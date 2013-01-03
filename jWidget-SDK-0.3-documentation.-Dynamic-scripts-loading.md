[<< jWidget SDK 0.3 documentation](jWidget-SDK-0.3-documentation)

jWidget SDK provides a capability to load JavaScript and CSS dynamically. This capability allows to optimize web application performance much better. For example, let our page attach some scripts statically on initial loading - the scripts neccessary to initialize the general part of application (core). As soon as user makes some action, for instance, clicked button to open a dialog/menu/panel, we'll load corresponding user interface dinamically. In other words, let our scripts and stylesheets to load on demand.

To make this possible, jWidget SDK provides a simple API for packages loading right from JavaScript code. To make this API available, you must set parameter `dynamicLoader` to `true` in [global config file](jWidget-SDK-0.3-documentation.-Global-config) `jwidget/build/config.json`. After that jWidget SDK will generate special header JS files for all packages in process of application build. Those files will contain metainfo about dynamic loading of corresponding packages. Also file `jwsdk.js`/`jwsdk.min.js` will be attached to all application pages. This file is located in document root folder and implements dynamic script loading API.

**Note:** `true` value in `dynamicLoader` parameter increases physical size of all packages and pages.

# Dynamic packages loading

Let one of scripts in `dependent` package wants to load `dynamic` package dynamically. To make this possible, you must add package `dynamic` into `loaders` parameter in `dependent` package config:

**dependent.json**

    {
        ...
        "loaders" : [
            "dynamic"
        ]
        ...
    }

If you would like to load some third party library like jQuery dynamically, you must write a full path to it there (see paragraph `loaders` in article [Packages config](jWidget-SDK-0.3-documentation.-Packages-config)):

    {
        ...
        "loaders" : [
            "dynamic",
            "thirdparty/jquery.js|auto"
        ]
        ...
    }

Now we can use [`JWSDK.loadPackage`](en-JWSDK.loadPackage) method to load any of those packages dynamically:

    JWSDK.loadPackage("dynamic", function() {
        // This function will be run as soon as package is loaded
        ...
    }, null, this);

or

    JWSDK.loadPackage("thirdparty/jquery.js|auto", function() {
        ...
    }, null, this);

The package will be loaded completely considering all its dependencies. All scripts and stylesheets which are already loaded won't be loaded again.

If you'll call this command once again, the package won't be loaded again but the function passed as a callback parameter will be called with 1 millisecond delay.

# Resource modification timestamp retrieving

You are able to retrieve last modification date for any resource in document root folder from your JavaScript code. It can be useful to prevent taking resource from browser cache even if it was modified on the server. To make this possible, you must add corresponding resource into `timestamps` list in your package config:

    {
        ...
        "timestamps" : [
            "application/videoPlayer.swf"
        ]
        ...
    }

Further, file modification date can be retrieved in Unix Timestamp format by [`JWSDK.getTimestamp`](en-JWSDK.getTimestamp) method call:

    var resourceName = "application/videoPlayer.swf";
    var url = "/" + resourceName + "?_dc=" + JWSDK.getTimestamp(resourceName);
