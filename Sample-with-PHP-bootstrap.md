This sample is preceded by [jWidget SDK setup instruction without native bootstrap](jWidget-SDK-setup-without-native-bootstrap). It describes how can you bind jWidget SDK with any server-side HTML generator like PHP without big effort.

Since this sample requires PHP, its demo-version doesn't exist on GitHub Pages.

[jWidget SDK setupwithout native bootstrap](jWidget-SDK-setup-without-native-bootstrap)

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
    git clone git://github.com/enepomnyaschih/jwsdk-servlet.git .

## 2.2. Download link

You can download the sample from [Downloads](https://github.com/enepomnyaschih/jwsdk-servlet/downloads) page (Button "Download as zip").

## 3. Apache configuration

If you have nice Apache configuration skill, then you must enable PHP and specify document root.

If previous paragraph is a real mess for you, I'll try to describe it in details. I'm able to configure Apache on Windows only, and here is the instruction:

1. Open folder `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (default Apache setup folder)
1. Open file `httpd.conf` in any text editor (for instance, Notepad++)
1. Find line `DocumentRoot "some path"` - replace with `DocumentRoot "<path_to_repository>/application/public"`
1. Find line `<Directory "some path">` - replace with `<Directory "<path_to_repository>/application/public">`
1. Check that there are lines starting from `PHPIniDir` and `LoadModule php5_module` in configuration file. If not, then most likely you haven't installed PHP yet or did it incorrectly
1. Save file
1. Click Apache icon in system tray once by left mouse button and select Apache 2.2 -> Restart
1. Verify configuration in your browser. For instance, file `sample/app.js` must be accessible by link <http://localhost/sample/app.js>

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

    application/.gitignore
    application/public/index.php
    application/public/sample.php
    application/public/sample/app.js
    application/public/sample/output.js
    application/public/sample/output/alert.js
    application/public/sample/output/console.js
    application/public/sample/output/document.js
    application/public/sample/styles.css
    application/public/thirdparty/jquery-1.7.1.js
    application/public/thirdparty/jquery-1.7.1.min.js
    jwidget/.gitignore
    jwidget/build/config.json
    jwidget/build/config/packages/sample.json
    jwidget/build/config/packages/sample/output.json
    jwidget/build/config/pages/sample.json
    jwidget/public/.htaccess
    jwidget/public/jwsdk.js
    jwidget/public/jwsdk.min.js

Let's review them one by one.

## 5.1. application/.gitignore, jwidget/.gitignore

The entire `application` folder has been created in this sample. It contains our PHP web application. The `jwidget` folder has been left outside just as a thirdparty component for our web application build via command line.

Build output files will be created in `application` folder, that's why we should add them into ignore-list.

**application/.gitignore**

    html
    public/build

**jwidget/.gitignore, the next lines are removed:**

    public/build
    public/pages

## 5.2. application/index.php

Home page <http://localhost/>. Redirects user to <http://localhost/sample.php> page. You can do the same via Apache RewriteRule, but this way is a little bit easier for us.

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <meta http-equiv="X-UA-Compatible" content="IE=9" />
            <script type="text/javascript" charset="utf-8">
                location.href = "/sample.php";
            </script>
        </head>
        <body>
        </body>
    </html>

## 5.3. application/sample.php

Main application page. PHP based HTML template.

Pay attention to `<?php include '../html/sample.html'; ?>` fragment - this is exactly a binding point between PHP and jWidget SDK. All other page appearance is left for developer to change. You are able to parse request parameters here, check authorization, execute database requests etc. Just don't type `<link>` and `<script>` tags explicitly to attach stylesheets and scripts - leave this work for jWidget SDK.

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <title>Sample jWidget SDK based application</title>
    <?php include '../html/sample.html'; ?>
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
            
            <a href="https://github.com/enepomnyaschih/jwsdk/wiki/Пример-без-первичного-загрузчика">Sample explaination in details</a>
        </body>
    </html>

## 5.4. Other files in application/public folder

Web content, source styles and scripts.

    application/public/sample/app.js
    application/public/sample/output.js
    application/public/sample/output/alert.js
    application/public/sample/output/console.js
    application/public/sample/output/document.js
    application/public/sample/styles.css
    application/public/thirdparty/jquery-1.7.1.js
    application/public/thirdparty/jquery-1.7.1.min.js

### 5.4.1. application/public/sample/app.js

This scripts will be attached to page <http://localhost/sample.php>. Application initialization is performed here.

    /*
        "sample" package is dependent on jQuery and "sample/output" packages.
        Hence they are definitely attached already.
    */
    
    jQuery(function() {
        /*
            Since we use application/build/config/templates/sample.html page
            template, the form for message input exists already, and we just
            need to show it and bind to "submit" event.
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

### 5.4.2. application/public/sample/output.js

This script is present at the very beginning of `sample/output` page and purposed just to define a namespace.

    /*
        We've created a separate file just to define a namespace. But it is
        fine! jWidget SDK will take care of performance: merge and compress
        all files together.
    */
    
    var Output = {};

### 5.4.3. application/public/sample/output/alert.js

First message output strategy.

    /*
        According to application/build/config/packages/sample/output.json,
        "Output" namespace is defined already, and we just need to add an
        element there.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 5.4.4. application/public/sample/output/console.js

Just another message output strategy.

    Output.console = function(message) {
        // "console" object doesn't exist in old browsers
        if (window.console)
            console.log(message);
    }

### 5.4.5. application/public/sample/output/document.js

Just another message output strategy.

    Output.document = function(message) {
        /*
            Package is dependent on jQuery package, so that is attached already.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 5.4.6. application/public/sample/styles.css

This stylesheet will be attached to page <http://localhost/sample.php>.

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

### 5.4.7. application/public/thirdparty/jquery-1.7.1.js, application/public/thirdparty/jquery-1.7.1.min.js

Both versions of jQuery file.

## 5.5. jwidget/build/config.json

This is a file of global jWidget SDK configuration. We've changed the path to document root and HTML-fragments storage path here.

    "publicPath" : "../../application/public",
    "pagesUrl"   : "../html"

## 5.6.1. jwidget/build/config/packages/sample.json, jwidget/build/config/packages/sample/output.json

Packages configuration.

### 5.6.1. sample.json

Main package of page <http://localhost/sample.php>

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
        
        "sample/output"              // Attach package jwidget/build/config/packages/sample/output.json
    ]

"resources" array contains the list of resources included into this package. JS and CSS files are listed here.

    "resources" : [
        "sample/styles.css", // Include stylesheet jwidget/public/sample/styles.css
        "sample/app.js"      // Include script jwidget/public/sample/app.js
    ]

### 5.6.2. sample/output.json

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

* [Packages config](jWidget-SDK-0.3-documentation.-Packages-config)

## 5.7. jwidget/build/config/pages/sample.json

<http://localhost/sample.php> page configuration file.

    {
        "template" : "sources",
        "package"  : "sample"
    }

Since we refuse native jWidget SDK bootstrap, let's select `sources` template for all pages (see [Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)). Это значит, что на выходе мы получим не полноценную страницу, а лишь HTML-фрагмент для подключения стилей и скриптов.

Для данной страницы выбран корневой пакет скриптов/стилей `sample`.

### Подробнее

* [Конфигурация страниц](Документация-jWidget-SDK-0.3.-Конфигурация-страниц)

## 5.8. jwidget/public

Папка `jwidget/public` удалена, поскольку веб-контент мы решили хранить в папке `application/public`.

# 6. Что еще мы можем увидеть в результате компиляции?

Все файлы и папки, перечисленные в этом пункте, создаются автоматически в процессе сборки приложения и включены в `application/.gitignore` и `jwidget/.gitignore`.

## 6.1. jwidget/build/build.log, build/yui.log

Логи компиляции. В первый лог дублируются сообщения, выводимые в консоль. Здесь вы можете найти даты компиляции, информацию о ходе компиляции, а также сообщения обо всех возникавших ошибках. Во второй лог попадают ошибки YUICompressor'а. Если такая ошибка произойдет, вы увидите ссылку сюда в основном логе.

## 6.2. jwidget/build/temp/buildcache.json

Сюда jWidget SDK сохраняет информацию о последней релизной сборке. Благодаря этому пакет не сжимается второй раз, если в нем не было никаких изменений.

## 6.3. jwidget/build/temp/merge

Вспомогательная папка. Здесь создаются промежуточные файлы релизной сборки. Каждый такой файл - это объединение всех исходных скриптов соответствующего пакета. Эти файлы впоследствии подвергаются сжатию YUICompressor'ом.

## 6.4. application/public/build/packages

Здесь создаются сжатые скрипты и стили пакетов. После релизной сборки вы найдете здесь несколько маленьких файлов: `sample.min.css`, `sample.min.js` и `sample/output.min.js`.

## 6.5. application/html

Конечный пункт процесса компиляции. Здесь вы найдете полученные на выходе HTML-фрагменты для подключения стилей/скриптов. Объем фрагмента зависит от режима компиляции. То есть в результате запуска `debug.bat` и `release.bat` в этой папке будут получаться разные HTML-файлы.

### Подробнее

* [Выходные файлы компиляции](Документация-jWidget-SDK-0.3.-Выходные-файлы-компиляции)

# 7. Заключение

В данном примере я попытался максимально подробно показать, как легко и эффективно jWidget SDK совмещается с серверными генераторами HTML, такими как PHP, JSP, ASP.Net и пр. Попробуйте создать свой проект по аналогии!

# Далее:

[Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)
