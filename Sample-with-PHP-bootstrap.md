This sample is preceded by [jWidget SDK setup instruction without native bootstrap](jWidget-SDK-setup-without-native-bootstrap). It describes how can you bind jWidget SDK with any server-side HTML generator like PHP without big effort.

Since this sample requires PHP, its demo-version doesn't exist on GitHub Pages.

[jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap)

# 1. Download sample

You can download the sample from [Downloads](https://github.com/enepomnyaschih/jwsdk-servlet/downloads) page (Button "Download as zip").

Extract the archive into arbitrary folder on your disk.

# 2. Setup jWidget SDK

You must setup jWidget SDK by instruction [jWidget SDK setup](jWidget-SDK-setup) (only steps 1, 2 and 3).

# 3. Web server configuration

Here is Apache configuration sample.

Configuration goals:

* Enable PHP
* Set DocumentRoot to `public` folder

The same step by step:

1. Open folder `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (default Apache setup folder)
1. Open file `httpd.conf` in any text editor (for instance, Notepad++)
1. Find line `DocumentRoot "some path"` - replace with `DocumentRoot "<path_to_repository>/public"`
1. Find line `<Directory "some path">` - replace with `<Directory "<path_to_repository>/public">`
1. Check that there are lines starting from `PHPIniDir` and `LoadModule php5_module` in configuration file. If not, then re-install PHP module for Apache
1. Save file
1. Click Apache icon in system tray once by left mouse button and select Apache 2.2 -> Restart
1. Verify configuration in your browser. For instance, file `sample/app.js` must be accessible by link <http://localhost/sample/app.js>

# 4. Run

Try link <http://localhost/> in your browser and you'll see a web page with a form.

# 5. Sample description

The project is created by template `project_template` in jWidget SDK folder. Let's review all project differences from this template there.

## 5.1. .gitignore

HTML fragments in `jwsdk-html` folder will be created instead of fully-functional pages in `public/pages` folder, so let's change ignore-list.

    -/public/pages
    +/jwsdk_html

## 5.2. public/index.php

Main application page. PHP based HTML template.

Pay attention to `<?php include '../jwsdk-html/index.html'; ?>` fragment - this is exactly a binding point between PHP and jWidget SDK. All other page appearance is left for developer to change. You are able to parse request parameters here, check authorization, execute database requests etc. Just don't type `<link>` and `<script>` tags explicitly to attach stylesheets and scripts - leave this work for jWidget SDK.

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <title>Sample jWidget SDK based application</title>
    <?php include '../jwsdk-html/index.html'; ?>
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
            <li><a href="https://github.com/enepomnyaschih/jwsdk/wiki/Sample-with-PHP-bootstrap">Sample explaination in details</a></li>
            <li><a href="https://github.com/enepomnyaschih/jwsdk/wiki/Пример-с-загрузчиком-PHP">Описание примера в деталях</a></li>
            </ul>
        </body>
    </html>

## 5.3. Other files in "public" folder

Web content, project source files.

    public/sample/app.js
    public/sample/output.js
    public/sample/output/alert.js
    public/sample/output/console.js
    public/sample/output/document.js
    public/sample/styles.css
    public/thirdparty/jquery-1.7.1.js
    public/thirdparty/jquery-1.7.1.min.js

### 5.3.1. public/sample/app.js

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

### 5.3.2. public/sample/output.js

This script is defined in the very beginning of `sample/output` package and aimed just to define a namespace.

    /*
        We created JS file just to define a namespace. But it is fine!
        jWidget SDK will take care of performance optimization: will merge
        this source file with other ones and compress them together.
    */
    
    var Output = {};

### 5.3.3. public/sample/output/alert.js

First message output way.

    /*
        According to jwsdk-config/packages/sample/output.json
        "Output" namespace exists already, so we just add an item here.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 5.3.4. public/sample/output/console.js

Second message output way.

    Output.console = function(message) {
        // In old browsers "console" object doesn't exist
        if (window.console)
            console.log(message);
    }

### 5.3.5. public/sample/output/document.js

Third message output way.

    Output.document = function(message) {
        /*
            The package requires jQuery, so it is guaranteed to be attached.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 5.3.6. public/sample/styles.css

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

### 5.3.7. public/thirdparty/jquery-1.7.1.js, public/thirdparty/jquery-1.7.1.min.js

Both jQuery file versions.

## 5.4. jwsdk-config/config.json

This is a file of global jWidget SDK configuration. We've changed the HTML-fragments storage path here.

    "pagesUrl" : "../jwsdk-html"

## 5.5. jwsdk-config/packages/sample.json, jwsdk-config/packages/sample/output.json

Packages configuration.

### 5.5.1. sample.json

Main package of page <http://localhost/index.php>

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

"requires" array contains the list of this package dependencies. So if this package is attached to some page, then all its dependencies will be attached before this package.

    "requires" : [
        "thirdparty/jquery.js|auto", // Attach thirdparty/jquery.js in debug build and thirdparty/jquery.min.js
                                     // in release one
        
        "sample/output"              // Attach package jwsdk-config/packages/sample/output.json
    ]

"resources" array contains the list of resources included into this package. JS and CSS files are listed here.

    "resources" : [
        "sample/styles.css", // Include stylesheet public/sample/styles.css
        "sample/app.js"      // Include script public/sample/app.js
    ]

### 5.5.2. sample/output.json

Several application classes are extracted into this package. It is dependent on jQuery as well, but nevertheless jWidget SDK won't attach it to the page twice.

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

## 5.6. jwsdk-config/pages/index.json

<http://localhost/index.php> page configuration file.

    {
        "template" : "sources",
        "package"  : "sample"
    }

Since we refuse native jWidget SDK bootstrap, let's select `sources` template for all pages (see [jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap)). It means that we'll get and HTML-fragment for stylesheets and scripts attachment in output instead of fully-functional HTML page.

We've selected `sample` root package for this page.

### More

* [Pages config](jWidget-SDK-0.4-documentation.-Pages-config)

# 6. What else can we find upon compilation?

All files and folders listed in this paragraph are created automatically during application build. They are included into `application/.gitignore` and `.gitignore`.

## 6.1. build.log, yui.log

Build logs. All console messages are duplicated into first log. You can find build dates, build progress info and all occured errors. Second log contains errors thrown by YUICompressor. If such error will occur, you'll find a reference to this log in main one.

## 6.2. jwsdk-config/temp/buildcache.json

jWidget SDK stores info about last release build here. It helps jWidget SDK to distinguish packages which weren't changed after last build, so they don't require a rebuild.

## 6.3. jwsdk-config/temp/merge

Temporary folder. Intermediate files are created here during release build. Every such file is a union of source files of corresponding package. These files are compressed by YUICompressor upon creation.

## 6.4. public/build/packages

The compressed scripts and stylesheets of the [package](jWidget-SDK-0.4-documentation.-Packages-config) are created here. You'll find next small files here after release build: `sample.min.css`, `sample.min.js` and `sample/output.min.js`.

## 6.5. jwsdk-html

Final destination of compilation process. You'll find output HTML fragments here. Fragment size is dependent on compilation mode. It means that different HTML files will appear here in result of `debug` and `release` run.

### More

* [Compilation output files](jWidget-SDK-0.4-documentation.-Compilation-output-files)

# 7. Conclusion

I've tried to describe how easy and effective can jWidget SDK be combined with server-side HTML generators like PHP, JSP, ASP.Net etc. Try to create your own project similarly!

# Next

[jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap)
