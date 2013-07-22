[<< jWidget SDK 0.4 documentation](jWidget-SDK-0.4-documentation)

Global jWidget SDK config is defined in `jwsdk-config/config.json` file.

Default global config file contents:

    {
        "packagesPath"  : "config/packages",
        "pagesPath"     : "config/pages",
        "templatesPath" : "config/templates",
        
        "publicPath"    : "../public",
        "buildUrl"      : "build",
        "pagesUrl"      : "pages",
        
        "tempPath"      : "temp",
        
        "urlPrefix"     : "/",
        "dynamicLoader" : false,
        "conversionLog" : false
    }

Global config should not be changed usually. All parameters are required. There is no other parameters. Standard comments like `// ...` and `/* ... */` are allowed to use in global config file.

Global config file encoding is UTF-8.

# Global config parameters description

## packagesPath

    "packagesPath" : "config/packages"

Required string parameter. Defines path to a folder of package configs relative to current directory (`jwsdk-config`).

### More

* [Packages config](jWidget-SDK-0.4-documentation.-Packages-config)

## pagesPath

    "pagesPath" : "config/pages"

Required string parameter. Defines path to a folder of page configs relative to current directory (`jwsdk-config`). This folder is read recursively while reading page configs.

### More

* [Pages config](jWidget-SDK-0.4-documentation.-Pages-config)

## templatesPath

    "templatesPath" : "config/templates"

Required string parameter. Defines path to a folder of page templates relative to current directory (`jwsdk-config`).

### More

* [Page templates](jWidget-SDK-0.4-documentation.-Page-templates)

## publicPath

    "publicPath" : "../public"

Required string parameter. Defines path to document root relative to current directory (`jwsdk-config`). Plays next roles:

* Paths to source CSS and JS-files in packages are defined relative to `publicPath`
* Global config parameters `buildUrl` and `pagesUrl` are defined relative to `publicPath`

## buildUrl

    "buildUrl" : "build"

Required string parameter. Defines path to a folder containing JS and CSS-files, which are generated automatically by jWidget SDK in process of build, relative to `publicPath`.

### More

* [Compilation output files](jWidget-SDK-0.4-documentation.-Compilation-output-files)

## pagesUrl

    "pagesUrl" : "pages"

Required string parameter. Defines path to a folder containing output HTML-files relative to `publicPath`. Plays next roles:

* Pages HTML-files are created here in process of build
* Request by URL `/<path_without_extension>` is Apache-redirected to `/pages/<path>.html` thanks to [native bootstrap](jWidget-SDK-0.4-documentation.-Native-bootstrap)
* Request by URL `/` is Apache-redirected to `/pages/index.html` thanks to [native bootstrap](jWidget-SDK-0.4-documentation.-Native-bootstrap)

### More

* [Pages config](jWidget-SDK-0.4-documentation.-Pages-config)
* [Native bootstrap](jWidget-SDK-0.4-documentation.-Native-bootstrap)
* [Compilation output files](jWidget-SDK-0.4-documentation.-Compilation-output-files)

## tempPath

    "tempPath" : "temp"

Required string parameter. Defines path to a folder containing temporary build files relative to current directory (`jwsdk-config`).

### More

* [Compilation output files](jWidget-SDK-0.4-documentation.-Compilation-output-files)

## urlPrefix

    "urlPrefix" : "/"

Required string parameter. Defines base URL for document folder content (`publicPath`). Should be used in rare cases when application has complicated Apache-redirections logic, so it is convenient to locate entire web content by specific base URL.

For example, let our project use WordPress, Java Spring and jWidget SDK at the same time. WordPress implements marketing part; Java and jWidget implement application part. Since WordPress makes Apache-redirections logic much more complex, it i convenient to locate entire application part web content by a single base URL, and Java part - by another base URL. For instance, request by base URL `/jwidget/` will retrieve some web content, request by base URL `/api/` will be sent to Java, and all other requests will be left for WordPress. This implementation will require decent Apache configuration skill.

Let `"urlPrefix" : "/jwidget/"`, and some package will contain next source files list in its config:

    "resources" : [
        "thirdparty/jquery-ui.css",
        "thirdparty/jquery-ui.js",
        "myapp/app.js"
    ]

Paths are defined relative to web-content directory (`publicPath`). So, output HTML-file will contain next fragment in result of compilation:

    <link rel="stylesheet" type="text/css" href="/jwidget/thirdparty/jquery-ui.css?timestamp=1234567890" />
    <script type="text/javascript" charset="utf-8" src="/jwidget/thirdparty/jquery-ui.js?timestamp=1234567890"></script>
    <script type="text/javascript" charset="utf-8" src="/jwidget/myapp/app.js?timestamp=1234567890"></script>

### More

* [Native bootstrap](jWidget-SDK-0.4-documentation.-Native-bootstrap)

## dynamicLoader

    "dynamicLoader" : false

Required boolean parameter. Enables/disabled feature of dynamic scripts loading. If parameter `dynamicLoader` is set to `true`, then jWidget SDK will create header JS-files for all packages automatically, and those files will contain information for dynamic loading. Also, special lidrary jwsdk.js from document root will be attached to all pages automatically. Since total size of th packages and pages will be bigger, we've decided to introduce this boolean global config option in jWidget SDK. If jWidget SDK will find some kind of dynamic loading information in package configuration files with `dynamicLoader` off, then compilation will be interrupted with an error.

### More

* [Dynamic scripts loading](jWidget-SDK-0.4-documentation.-Dynamic-scripts-loading)

## conversionLog

    "conversionLog" : false

Required boolean parameter. Enables detailed log for all resource conversions.
