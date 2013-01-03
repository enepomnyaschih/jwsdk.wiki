This is a base sample of the simplest jWidget SDK based application.

[Demo on GitHub Pages](http://enepomnyaschih.github.com/jwsdk-sample)

[jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap)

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
    git clone git://github.com/enepomnyaschih/jwsdk-sample.git .

## 2.2. Download link

You can download the sample from [Downloads](https://github.com/enepomnyaschih/jwsdk-sample/downloads) page (Button "Download as zip").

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

If you've downloaded the sample via Git, then it is easy to view all its differencies compared to jWidget SDK itself:

    cd sample
    git remote add jwsdk git://github.com/enepomnyaschih/jwsdk.git
    git fetch jwsdk
    git diff jwsdk/master --name-only

You'll see all files related to this specific sample. Here is their list:

    jwidget/build/config/packages/sample.json
    jwidget/build/config/packages/sample/output.json
    jwidget/build/config/pages/index.json
    jwidget/build/config/pages/sample.json
    jwidget/build/config/templates/sample.html
    jwidget/public/sample/app.js
    jwidget/public/sample/output.js
    jwidget/public/sample/output/alert.js
    jwidget/public/sample/output/console.js
    jwidget/public/sample/output/document.js
    jwidget/public/sample/styles.css
    jwidget/public/thirdparty/jquery-1.7.1.js
    jwidget/public/thirdparty/jquery-1.7.1.min.js

Let's review them one by one.

## 5.1. jwidget/build/config/packages/sample.json, jwidget/build/config/packages/sample/output.json

Package configs.

### 5.1.1. sample.json

Main package of <http://localhost/sample/> page.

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
        
        "sample/output"              // Attach package jwidget/build/config/packages/sample/output.json
    ]

"resources" array contains list of all resources included into this package. JS and CSS are listed here.

    "resources" : [
        "sample/styles.css", // Include stylesheet jwidget/public/sample/styles.css
        "sample/app.js"      // Include script file jwidget/public/sample/app.js
    ]

### 5.1.2. sample/output.json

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

* [Packages config](jWidget-SDK-0.3-documentation.-Packages-config)

## 5.2. jwidget/build/config/pages/index.json, jwidget/build/config/pages/sample.json

Page config files.

### 5.2.1. index.json

Homepage <http://localhost/> configuration file. Thanks to native `redirect` template of jWidget SDK this page will just redirect user to a page <http://localhost/sample/>.

    {
        "template" : "redirect", // Page template
        "redirect" : "/sample"   // Redirection destination
    }

### 5.2.2. sample.json

<http://localhost/sample/> page config file.

    {
        "template" : "sample",
        "title"    : "Sample jWidget SDK based application",
        "package"  : "sample"
    }

`sample` HTML-template, `Sample jWidget SDK based application` title and `sample` scripts/stylesheets root package are selected for this page.

### More

* [Pages config](jWidget-SDK-0.3-documentation.-Pages-config)

## 5.3. jwidget/build/config/templates/sample.html

HTML-template file used by <http://localhost/sample/> page. File contents:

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
    Copyright (C) 2012 Egor Nepomnyaschih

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
            
            <a href="https://github.com/enepomnyaschih/jwsdk/wiki/Sample-with-native-bootstrap">Sample explaination in details</a>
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

* [Page templates](jWidget-SDK-0.3-documentation.-Page-templates)

## 5.4. Files in jwidget/public folder

Web content, project source files.

    jwidget/public/sample/app.js
    jwidget/public/sample/output.js
    jwidget/public/sample/output/alert.js
    jwidget/public/sample/output/console.js
    jwidget/public/sample/output/document.js
    jwidget/public/sample/styles.css
    jwidget/public/thirdparty/jquery-1.7.1.js
    jwidget/public/thirdparty/jquery-1.7.1.min.js

### 5.4.1. jwidget/public/sample/app.js

This script will be attached to a page <http://localhost/sample/>. Application initialization is performed here.

    /*
        "sample" package requires jQuery and "sample/output" packages.
        That's why they are guaranteed to be defined here.
    */
    
    jQuery(function() {
        /*
            Since we use jwidget/build/config/templates/sample.html page template,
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

### 5.4.2. jwidget/public/sample/output.js

This script is defined in the very beginning of `sample/output` package and aimed just to define a namespace.

    /*
        We created JS file just to define a namespace. But it is fine!
        jWidget SDK will take care of performance optimization: will merge
        this source file with other ones and compress them together.
    */
    
    var Output = {};

### 5.4.3. jwidget/public/sample/output/alert.js

First message output way.

    /*
        According to jwidget/build/config/packages/sample/output.json
        "Output" namespace exists already, so we just add an item here.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 5.4.4. jwidget/public/sample/output/console.js

Second message output way.

    Output.console = function(message) {
        // In old browsers "console" object doesn't exist
        if (window.console)
            console.log(message);
    }

### 5.4.5. jwidget/public/sample/output/document.js

Third message output way.

    Output.document = function(message) {
        /*
            The package requires jQuery, so it is guaranteed to be attached.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 5.4.6. jwidget/public/sample/styles.css

These stylesheet is attached to <http://localhost/sample/> page.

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

### 5.4.7. jwidget/public/thirdparty/jquery-1.7.1.js, jwidget/public/thirdparty/jquery-1.7.1.min.js

Both jQuery file versions.

# 6. What else can we find in result of project build?

All files and folders listed here are created in process of application build automatically and they are defined in `.gitignore` file.

## 6.1. build/build.log, build/yui.log

Compilation logs. First log replicates all messages printed into console. You'll find here compilation dates, info about compilation process and messages about all occured errors. Second log contains last errors of YUICompressor. If YUICompressor will run into any errors, you'll see a link to this log in main build log.

## 6.2. build/temp/buildcache.json

jWidget SDK stores info about last release build here. The main purpose of this file is to prevent excessive package rebuilding if this package wasn't modified since last release build.

## 6.3. build/temp/merge

Temporary folder. Intermediate files of release build are created here. These files are made as merged versions of all source files in corresponding [package](jWidget-SDK-0.3-documentation.-Packages-config). These files will be compressed by YUICompressor later.

## 6.4. public/build/packages

The compressed scripts and stylesheets of the [package](jWidget-SDK-0.3-documentation.-Packages-config) are created here. You'll find next small files here after release build: `sample.min.css`, `sample.min.js` and `sample/output.min.js`.

## 6.5. public/pages

Final destination of compilation process. You'll find output [HTML pages](jWidget-SDK-0.3-documentation.-Pages-config) here. Page size is dependent on compilation mode. It means that different HTML files will appear here in result of `debug.bat` and `release.bat` run.

### More

* [Compilation output files](jWidget-SDK-0.3-documentation.-Compilation-output-files)

# 7. Conclusion

I've tried to describe the main details of jWidget SDK based application in this sample. Try to create your own project similarly!

# Next

[jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap)
