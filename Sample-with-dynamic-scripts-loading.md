This sample will show how can dynamic script loading be involved into jWidget SDK based project. We recommend to take a look at [sample with native bootstrap](Sample-with-native-bootstrap) first because current sample is presented as that one's continue.

Main data input form is loaded statically in this sample, but output strategies (`alert`, `console`, `document`) are loaded dynamically right after "Submit" button click. Only one output strategy which is selected by user will be loaded. All output strategies are dependent on common base `sample/output`, so it will be loaded dynamically right before specific output strategy loading.

[GitHub Pages demo version](http://enepomnyaschih.github.com/jwsdk-dynamic)

[Documentation. Dynamic scripts loading](jWidget-SDK-0.4-documentation.-Dynamic-scripts-loading)

# 1. Download sample

You can download the sample from [Downloads](https://github.com/enepomnyaschih/jwsdk-dynamic/downloads) page (Button "Download as zip").

Extract the archive into arbitrary folder on your disk.

# 2. Setup jWidget SDK

You must setup jWidget SDK by instructions:

1. [jWidget SDK setup](jWidget-SDK-setup) (only steps 1, 2 and 3)
1. [jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap) (only steps 5.2 and 6)

# 3. Run

Try link <http://localhost/> in your browser and you'll see a web page with a form.

# 4. Sample description

This sample is based on [Sample with native bootstrap](Sample-with-native-bootstrap). Let's review all differences of these 2 samples.

## 4.1. jwsdk-config/config.json

Dynamic package loading option is toggled on in global configuration file.

    "dynamicLoader" : true

## 4.2. jwsdk-config/packages

Package configuration files are changed to describe dynamic loading parameters.

### 4.2.1. jwsdk-config/packages/sample.json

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

### 4.2.2. jwsdk-config/packages/sample/output.json

Common base of `alert`, `console` and `document`.

    {
        "requires" : [
            "thirdparty/jquery-1.7.1.js|auto"
        ],
        
        "resources" : [
            "sample/output.js"
        ]
    }

### 4.2.3. jwsdk-config/packages/sample/output/alert.json

This package is loaded dynamically.

    {
        "requires" : [
            "sample/output"
        ],
        
        "resources" : [
            "sample/output/alert.js"
        ]
    }

### 4.2.4. jwsdk-config/packages/sample/output/console.json

This package is loaded dynamically.

    {
        "requires" : [
            "sample/output"
        ],
        
        "resources" : [
            "sample/output/console.js"
        ]
    }

### 4.2.5. jwsdk-config/packages/sample/output/document.json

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

## 4.3. public/sample/app.js

Load a neccessary package before outputing the message.

    ...
    JWSDK.loadPackage("sample/output/" + outputType, function() {
        Output[outputType](message);
    });
    ...

## 4.4. public/sample/output/document.css, public/sample/styles.css

Next CSS-rule is extracted to `sample/output/document` package and loaded dynamically.

    .message
    {
        background-color: lightgray;
        font-family: monospace;
        font-weight: bold;
    }

# 5. Conclusion

I've tried to describe the main details of dynamic loading involving into jWidget SDK based project. Try to create your own project similarly!

[jWidget SDK setup](jWidget-SDK-setup)
