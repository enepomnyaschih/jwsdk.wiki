[<< jWidget SDK 0.4 documentation](jWidget-SDK-0.4-documentation)

It is neccessary to group up source files while developing an application based on jWidget SDK. Those groups are named "packages". For example, you can extract all files of some JavaScript-framework into a package. You should extract common files of all pages or a group of pages into single package. Specific files of every page in your application should be extracted into other packages.

**Package** is a JS and CSS minification unit of an application. Every package will be converted to a single MIN.JS and single MIN.CSS file in process of release build (if there is at least one JS/CSS file in the package correspondingly). Consider this definition while grouping up your sources.

If a package is attached to a page, then it will be expanded to a range of `<script>`/`<link>` tags in process of debug build. In process of release build, single MIN.JS-file and a single MIN.CSS-file will be created and package will be expanded into a single `<script>` tag and a single `<link>` tag pointing to these files. The package is attached to a page via `package` parameter in [page config](jWidget-SDK-0.4-documentation.-Pages-config):

    {
        "package" : "sample/base", // Load package jwsdk-config/packages/sample/base.json
                                   // with all dependencies
        ...
    }

Package configuration files are located in folder `jwsdk-config/packages`, they are UTF-8 encoded and have `json` extension. There are no any package config files in standard jWidget SDK download, so you must create them from scratch based on documentation and samples. Here is a sample package config:

    {
        // Dependencies that must be attached to a page before this package
        "requires" : [
            // Single source file
            "thirdparty/jquery/jquery.template.js",
            
            // jquery.js or jquery.min.js, considering build mode
            "thirdparty/jquery.js|auto",
            
            // Another package
            "sample/app"
        ],
        
        // Please prepare information for next packages' dynamic loading
        "loaders" : [
            "ui/grid",
            "ui/form"
        ],
        
        // Include next resources to a package
        "resources" : [
            "ui/styles.css",
            
            "ui/index.js",
            
            "ui/jquery.patch.js",
            "ui/core.js",
            "ui/component.js",
            "ui/component/addConfig.js",
            "ui/plugin.js",
            "ui/syncher.js",
            "ui/button.js"
        ],
        
        // Please prepare information about modification dates of next files
        "timestamps" : [
            "ui/videoPlayer.swf",
            "ui/logo.png"
        ]
    }

All parameters are optional. There is no other parameters. Standard comments like `// ...` and `/* ... */` are allowed to use in global config file.

# Package config parameters description

## requires

Array of packages which this package is dependent on. 3 ways of package definition are supported:

    // Specific file as a package
    "thirdparty/jquery/jquery.template.min.js"
    
    // jquery.js or jquery.min.js, considering build mode
    "thirdparty/jquery.js|auto"
    
    // Package name
    "sample/app"

### Simple JS/CSS-file definition

    "thirdparty/jquery/jquery.template.min.js"

If path is defined with `js`/`css` extension, then this line as treated as a simple JS/CSS-file attachment. Such JS/CSS-file is attached to a page with a single tag `<script>`/`<link>`. Result will be equal in both build modes. It is not recommended to use this way of package definition except the case if you have a single MIN.JS/CSS-file of foreign library which doesn't have debug (uncompressed) version.

### Selective JS/CSS-file definition

    "thirdparty/jquery.js|auto"

If line is finished with `|auto` suffix, then this line is treated as a selective JS/CSS-file attachment. You must have 2 files to make use of this definition type: with extensions `js`/`css` and `min.js`/`min.css`. The files must be equal functionally, but first one must have understandable code, and second one must be compressed. The file is attached with a single `<script>`/`<link>` tag in process of compilation. Result will depend on build mode: JS/CSS-file will be attached in debug mode, and MIN.JS/CSS-file will be attached in release mode. For example, one of the next files will be attached in a sample above:

    thirdparty/jquery.js
    thirdparty/jquery.min.js

This definition way is convenient to attach foreign libraries which have both versions of a file.

### Package definition

    "sample/app"

If path is defined without an extension, then this line is treated as a package attachment. The package will expand into a range of `<script>`/`<link>` tags in debug mode. In release mode, it will generate a single MIN.JS-file and a single MIN.CSS-file, so entire package will expand into a single `<script>` tag and a single `<link>` tag which point to these files. This mode is recommended to use for source code of your application and internal libraries.

## loaders

Array of packages which will be loaded dynamically from the scripts of this package. The option is available only if `dynamicLoader` parameter of global config is set to `true`. Package definition ways are the same as for `requires` parameter.

### More

* [Dynamic scripts loading](jWidget-SDK-0.4-documentation.-Dynamic-scripts-loading)

## resources

List of resources included into this package. You must enumerate all JS and CSS files of this package relative to document root folder. If the resource is defined with a string, then its type is detected automatically by extension:

    "resources" : [
        "application/styles.css",  // attach a stylesheet
        "application/base.js",     // attach a script
        "application/styles.sass", // attach a stylesheet is Sass format
        "application/styles.scss", // attach a stylesheet is Scss format
        "application/styles.less", // attach a stylesheet is LESS format
        "application/styles.styl"  // attach a stylesheet is Stylus format
    ]

If file type can not be detected by an extension, then you can define it explicitly:

    "resources" : [
        {
            "path" : "application/styles.st",
            "type" : "css"
        },
        {
            "path" : "application/base.inc",
            "type" : "js"
        }
    ]

In addition to JS and CSS-files, there is support for JSON, TXT and HTML-files, which are converted to JS for static attachment.

### More

* [Resources attachment](jWidget-SDK-0.4-documentation.-Resources-attachment)

## timestamps

Array of additional resources which your JavaScript wants to know last modification date of. Paths to resources are defined relative to document root folder.

### More

* [Dynamic scripts loading](jWidget-SDK-0.4-documentation.-Dynamic-scripts-loading)
