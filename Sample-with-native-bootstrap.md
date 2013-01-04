This is a base sample of the simplest jWidget SDK based application.

[Demo on GitHub Pages](http://enepomnyaschih.github.com/jwsdk-sample)

[jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap)

# 1. Download sample

You can download the sample from [Downloads](https://github.com/enepomnyaschih/jwsdk-sample/downloads) page (Button "Download as zip").

Extract the archive into arbitrary folder on your disk.

# 2. Setup jWidget SDK

You must setup jWidget SDK by instructions:

1. [jWidget SDK setup](jWidget-SDK-setup) (only steps 1, 2 and 3)
1. [jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap) (only steps 5.2 and 6)

# 3. Run

Try link <http://localhost/> in your browser and you'll see a web page with a form.

# 4. Sample description

The project is created by template `project_template` in jWidget SDK folder. Let's review all project differences from this template there.

## 4.1. jwsdk-config/packages/sample.json, jwsdk-config/packages/sample/output.json

Package configs.

### 4.1.1. sample.json

Main package of <http://localhost/> page.

    {
        "requires" : [
            "thirdparty/jquery-1.7.1.js|auto",
            "sample/output"
        ],
        
        "resources" : [
            "sample/styles.css",
            "sample/app.js"
        ]
    }

"requires" array contains list of all dependencies of this package. So, if this package is attached to some page, then all its dependencies will be attached to this page right before this package.

    "requires" : [
        "thirdparty/jquery.js|auto", // Attach thirdparty/jquery.js in debug version or thirdparty/jquery.min.js
                                     // in release version
        
        "sample/output"              // Attach package jwsdk-config/packages/sample/output.json
    ]

"resources" array contains list of all resources included into this package. JS and CSS are listed here.

    "resources" : [
        "sample/styles.css", // Include stylesheet public/sample/styles.css
        "sample/app.js"      // Include script file public/sample/app.js
    ]

### 4.1.2. sample/output.json

Several application classes are extracted into this package. It depends on jQuery too, but don't worry - jWidget SDK won't attach in to a page twice.

    {
        "requires" : [
            "thirdparty/jquery-1.7.1.js|auto"
        ],
        
        "resources" : [
            "sample/output.js",
            "sample/output/alert.js",
            "sample/output/console.js",
            "sample/output/document.js"
        ]
    }

### More

* [Packages config](jWidget-SDK-0.4-documentation.-Packages-config)

## 4.2. jwsdk-config/pages/index.json

Homepage <http://localhost/> configuration file.

    {
        "template" : "sample",
        "title"    : "Sample jWidget SDK based application",
        "package"  : "sample"
    }

`sample` HTML-template, `Sample jWidget SDK based application` title and `sample` scripts/stylesheets root package are selected for this page.

### More

* [Pages config](jWidget-SDK-0.4-documentation.-Pages-config)

## 4.3. jwsdk-config/templates/sample.html

HTML-template file used by the page. File contents:

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <title>${title}</title>
    ${sources}
        </head>
        <body>
            <pre>
    Copyright (C) 2013 Egor Nepomnyaschih

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU Lesser General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU Lesser General Public License for more details.

    You should have received a copy of the GNU Lesser General Public License
    along with this program.  If not, see &lt;http://www.gnu.org/licenses/&gt;.
            </pre>
            
            ${?debug}
            <h3>This is debug version!</h3>
            ${?end}
            
            ${?release}
            <h3>This is release version!</h3>
            ${?end}
            
            <form class="message-form">
                <div>
                    <label>
                        <span>Message:</span>
                        <input type="text" class="message-text"></input>
                    </label>
                </div>
                <div>
                    <label>
                        <span>Output:</span>
                        <select class="message-type">
                            <option value="alert">Show in alert box</option>
                            <option value="console">Log into console</option>
                            <option value="document">Print into document</option>
                        </select>
                    </label>
                </div>
                <input type="submit" value="Submit"></input>
            </form>
            
            <hr>
            
            <ul>
            <li><a href="https://github.com/enepomnyaschih/jwsdk/wiki/Sample-with-native-bootstrap">Sample explaination in details</a></li>
            <li><a href="https://github.com/enepomnyaschih/jwsdk/wiki/Пример-с-первичным-загрузчиком">Описание примера в деталях</a></li>
            </ul>
        </body>
    </html>

The next variables are used in the template:

* `${title}` - the title defined in page config
* `${sources}` - reserved variable: `<link>` and `<script>` tags list for all page CSS and JS files attachment

Also, next special tags are used for selective compilation:

    <!-- This fragment will be included to a page in debug version only -->
    ${?debug}
    <h3>This is debug version!</h3>
    ${?end}
    
    <!-- This fragment will be included to a page in release version only -->
    ${?release}
    <h3>This is release version!</h3>
    ${?end}

### More

* [Page templates](jWidget-SDK-0.4-documentation.-Page-templates)

## 4.4. Files in public folder

Web content, project source files.

    public/sample/app.js
    public/sample/output.js
    public/sample/output/alert.js
    public/sample/output/console.js
    public/sample/output/document.js
    public/sample/styles.css
    public/thirdparty/jquery-1.7.1.js
    public/thirdparty/jquery-1.7.1.min.js

### 4.4.1. public/sample/app.js

This script will be attached to a page <http://localhost/>. Application initialization is performed here.

    /*
        "sample" package requires jQuery and "sample/output" packages.
        That's why they are guaranteed to be defined here.
    */
    
    jQuery(function() {
        /*
            Since we use jwsdk-config/templates/sample.html page template,
            form for message entering exists already, we just need to show it and
            attach submit handler.
        */
        
        var formEl = jQuery(".message-form");
        
        formEl.show();
        
        formEl.submit(function(event) {
            event.preventDefault();
            
            var message    = jQuery(".message-text").val();
            var outputType = jQuery(".message-type").val();
            
            Output[outputType](message);
        });
        
        jQuery(".message-text").focus();
    });

### 4.4.2. public/sample/output.js

This script is defined in the very beginning of `sample/output` package and aimed just to define a namespace.

    /*
        We created JS file just to define a namespace. But it is fine!
        jWidget SDK will take care of performance optimization: will merge
        this source file with other ones and compress them together.
    */
    
    var Output = {};

### 4.4.3. public/sample/output/alert.js

First message output way.

    /*
        According to jwsdk-config/packages/sample/output.json
        "Output" namespace exists already, so we just add an item here.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 4.4.4. public/sample/output/console.js

Second message output way.

    Output.console = function(message) {
        // In old browsers "console" object doesn't exist
        if (window.console)
            console.log(message);
    }

### 4.4.5. public/sample/output/document.js

Third message output way.

    Output.document = function(message) {
        /*
            The package requires jQuery, so it is guaranteed to be attached.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 4.4.6. public/sample/styles.css

These stylesheet is attached to <http://localhost/> page.

    .message
    {
        background-color: lightgray;
        font-family: monospace;
        font-weight: bold;
    }
    
    .message-form > div > label > span
    {
        display: inline-block;
        width: 120px;
    }
    
    .message-form > div > label > input[type="text"]
    {
        width: 200px;
    }
    
    .message-form > div > label > select
    {
        width: 204px;
    }

### 4.4.7. public/thirdparty/jquery-1.7.1.js, public/thirdparty/jquery-1.7.1.min.js

Both jQuery file versions.

# 5. What else can we find in result of project build?

All files and folders listed here are created in process of application build automatically and they are defined in `.gitignore` file.

## 5.1. build/build.log, build/yui.log

Compilation logs. First log replicates all messages printed into console. You'll find here compilation dates, info about compilation process and messages about all occured errors. Second log contains last errors of YUICompressor. If YUICompressor will run into any errors, you'll see a link to this log in main build log.

## 5.2. build/temp/buildcache.json

jWidget SDK stores info about last release build here. The main purpose of this file is to prevent excessive package rebuilding if this package wasn't modified since last release build.

## 5.3. build/temp/merge

Temporary folder. Intermediate files of release build are created here. These files are made as merged versions of all source files in corresponding [package](jWidget-SDK-0.4-documentation.-Packages-config). These files will be compressed by YUICompressor later.

## 5.4. public/build/packages

The compressed scripts and stylesheets of the [package](jWidget-SDK-0.4-documentation.-Packages-config) are created here. You'll find next small files here after release build: `sample.min.css`, `sample.min.js` and `sample/output.min.js`.

## 5.5. public/pages

Final destination of compilation process. You'll find output [HTML pages](jWidget-SDK-0.4-documentation.-Pages-config) here. Page size is dependent on compilation mode. It means that different HTML files will appear here in result of `debug.bat` and `release.bat` run.

### More

* [Compilation output files](jWidget-SDK-0.4-documentation.-Compilation-output-files)

# 6. Conclusion

I've tried to describe the main details of jWidget SDK based application in this sample. Try to create your own project similarly!

# Next

[jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap)
