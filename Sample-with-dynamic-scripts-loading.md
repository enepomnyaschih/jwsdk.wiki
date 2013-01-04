This sample will show how can dynamic script loading be involved into jWidget SDK based project. We recomment to take a look at [sample with native bootstrap](Sample-with-native-bootstrap) first because current sample is presented as that one's continue.

Main data input form is loaded statically in this sample, but output strategies (`alert`, `console`, `document`) are loaded dynamically right after "Submit" button click. Only one output strategy which is selected by user will be loaded. All output strategies are dependent on common base `sample/output`, so it will be loaded dynamically right before specific output strategy loading.

[GitHub Pages demo version](http://enepomnyaschih.github.com/jwsdk-dynamic)

[Documentation. Dynamic scripts loading](jWidget-SDK-0.3-documentation.-Dynamic-scripts-loading)

# 1. Prerequisites

The next programs are neccessary to run this sample:

* JRE 7+
* Apache 2.2+
* PHP 5.2.9+

# 2. Download sample

## 2.1. As Git remote repository

If you work with Git, it will be convenient for you to download sample sources as remote repository:

    mkdir sample
    cd sample
    git clone git://github.com/enepomnyaschih/jwsdk-dynamic.git .

## 2.2. Download link

You can download the sample from [Downloads](https://github.com/enepomnyaschih/jwsdk-dynamic/downloads) page (Button "Download as zip").

## 3. Apache configuration

If you have nice Apache configuration skill, then you must enable `mod_rewrite`, specify document root and allow `.htaccess` overrides. You'll be able to modify `.htaccess` file later to override routing rules.

If previous paragraph is a real mess for you, I'll try to describe it in details. I'm able to configure Apache on Windows only, and here is the instruction:

1. Open folder `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (default Apache setup folder)
1. Open file `httpd.conf` in any text editor (for instance, Notepad++)
1. Find line `#LoadModule rewrite_module modules/mod_rewrite.so` - delete the `#` at the left
1. Find line `DocumentRoot "some path"` - replace with `DocumentRoot "<path_to_repository>/jwidget/public"`
1. Find line `<Directory "some path">` - replace with `<Directory "<path_to_repository>/jwidget/public">`
1. In the same `<Directory>` fragment fine line `AllowOverride None` - replace with `AllowOverride All`
1. Save file
1. Click Apache icon in system tray once by left mouse button and select Apache 2.2 -> Restart
1. Verify configuration in your browser. For instance, file `jwsdk.js` must be accessible by link <http://localhost/jwsdk.js>

# 4. Build and run

Build the project from command line in `jwidget/build` directory.

Run script `debug.bat`/`debug.sh`/`php build.php debug` to build debug version.

Run script `release.bat`/`release.sh`/`php build.php release` to build release version.

Next, try link <http://localhost/> in your browser and you'll see a web page with a form.

# 5. Sample description

This sample is based on [Sample with native bootstrap](Sample-with-native-bootstrap). If you've downloaded the sample via Git, then it is easy to view all differences of these 2 sample:

    cd sample
    git remote add jwsdk-sample git://github.com/enepomnyaschih/jwsdk-sample.git
    git fetch jwsdk-sample
    git diff jwsdk-sample/master --name-only

You'll see all files related to this specific sample. Here is their list:

    jwidget/build/config.json
    jwidget/build/config/packages/sample.json
    jwidget/build/config/packages/sample/output.json
    jwidget/build/config/packages/sample/output/alert.json
    jwidget/build/config/packages/sample/output/console.json
    jwidget/build/config/packages/sample/output/document.json
    jwidget/build/config/templates/sample.html
    jwidget/public/sample/app.js
    jwidget/public/sample/output/document.css
    jwidget/public/sample/styles.css

Let's review them one by one.

## 5.1. jwidget/build/config.json

Dynamic package loading option is toggled on in global configuration file.

    "dynamicLoader" : true

## 5.2. jwidget/build/config/packages

Package configuration files are changed to describe dynamic loading parameters.

### 5.2.1. jwidget/build/config/packages/sample.json

`sample/output` package is not included into `requires` list now. Instead, that package is splitted into 3 parts `alert`, `console` and `document`. Each of these parts is dependent on common base. These parts are defined in `loaders` list to make them loadable dynamically.

    {
        "requires" : [
            "thirdparty/jquery-1.7.1.js|auto"
        ],
        
        "loaders" : [
            "sample/output/alert",
            "sample/output/console",
            "sample/output/document"
        ],
        
        "resources" : [
            "sample/styles.css",
            "sample/app.js"
        ]
    }

### 5.2.2. jwidget/build/config/packages/sample/output.json

Common base of `alert`, `console` and `document`.

    {
        "requires" : [
            "thirdparty/jquery-1.7.1.js|auto"
        ],
        
        "resources" : [
            "sample/output.js"
        ]
    }

### 5.2.3. jwidget/build/config/packages/sample/output/alert.json

This package is loaded dynamically.

    {
        "requires" : [
            "sample/output"
        ],
        
        "resources" : [
            "sample/output/alert.js"
        ]
    }

### 5.2.4. jwidget/build/config/packages/sample/output/console.json

This package is loaded dynamically.

    {
        "requires" : [
            "sample/output"
        ],
        
        "resources" : [
            "sample/output/console.js"
        ]
    }

### 5.2.5. jwidget/build/config/packages/sample/output/document.json

This package is loaded dynamically. Take a note that CSS can be loaded dynamically as well.

    {
        "requires" : [
            "sample/output"
        ],
        
        "resources" : [
            "sample/output/document.css",
            "sample/output/document.js"
        ]
    }

## 5.3. jwidget/build/config/templates/sample.html

Link to a sample has been changed.

    -<a href="https://github.com/enepomnyaschih/jwsdk/wiki/Пример-с-первичным-загрузчиком">Sample explaination in details</a>
    +<a href="https://github.com/enepomnyaschih/jwsdk/wiki/Пример-с-динамической-загрузкой-скриптов">Sample explaination in details</a>

## 5.4. jwidget/public/sample/app.js

Load a neccessary package before outputing the message.

    ...
    JWSDK.loadPackage("sample/output/" + outputType, function() {
        Output[outputType](message);
    });
    ...

## 5.5. jwidget/public/sample/output/document.css, jwidget/public/sample/styles.css

Next CSS-rule is extracted to `sample/output/document` package and loaded dynamically.

    .message
    {
        background-color: lightgray;
        font-family: monospace;
        font-weight: bold;
    }

# 6. Conclusion

I've tried to describe the main details of dynamic loading involving into jWidget SDK based project. Try to create your own project similarly!

[jWidget SDK setup](jWidget-SDK-setup)
