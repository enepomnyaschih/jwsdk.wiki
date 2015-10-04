[<< JavaScript API](jWidget-SDK-documentation.-Dynamic-scripts-loading)

**Function** `JWSDK.loadPackage`(`packageName`:`String`, `success`:`Function`, `error`:`Function`, `scope`:`Object`)

Starts package dynamic loading. Possible values:

* jWidget SDK package name, for instance, `sample/package`
* Path to JS or CSS file relative to document root folder, for instance, `thirdparty/jquery.js`
* Path to JS or CSS file relative to document root folder with selective attachment considering build mode, for instance, `thirdparty/jquery.js|auto`

See section [Packages config](jWidget-SDK-documentation.-Packages-config) to find more info about packages attachment notation.

Loaded package must be registered in current package config ("current" is the package containing script which triggers dynamic loading). Package is registered by its inclusion into `loaders` list of package config:

    {
        ...
        "loaders" : [
            "dynamic",
            "thirdparty/jquery.js|auto"
        ]
        ...
    }

`success` handler will be called in result of successful package loading. If loading resulted in error, `error` handler will be called. Both handlers will be called in `scope` context.

The package will be loaded completely considering all its dependencies. All scripts and stylesheets which were loaded earlier won't be loaded again.

If you'll call this command second time, the package won't be loaded again, but the callback function will be called with 1 millisecond delay.

**Sample**

    JWSDK.loadPackage("dynamic", function() {
        ...
    }, null, this);

## Arguments

### packageName

`packageName`:`String`

Required argument. Loaded package name.

### success

`success`:`Function`

Optional argument. Successful package loading handler.

### success

`error`:`Function`

Optional argument. Package loading error handler.

### scope

`scope`:`Function`

Optional argument. `success` and `error` call context.
