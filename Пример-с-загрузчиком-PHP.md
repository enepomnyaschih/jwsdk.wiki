Данный пример опирается на [инструкцию по установке jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика). Он описывает, как можно без труда совместить jWidget SDK с таким серверным генератором HTML, как PHP.

Поскольку для работы примера необходим PHP, его демо-версия на GitHub Pages отсутствует.

[Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)

# 1. Подготовка к установке

Для работы примера необходимы следующие программы:

* JRE 7+
* Apache 2.2+
* PHP 5.2.9+

# 2. Скачать пример

## 2.1. Как удаленный репозиторий Git

Если вы работаете с Git, будет удобно скачать код примера через удаленный репозиторий:

    mkdir sample
    cd sample
    git clone git://github.com/enepomnyaschih/jwsdk-servlet.git .

## 2.2. Скачать архивом

Можно скачать пример со страницы [Downloads](https://github.com/enepomnyaschih/jwsdk-servlet/downloads) (Кнопка "Download as zip").

## 3. Конфигурация Apache

Если вы хорошо владеете навыком конфигурации Apache, то нужно включить PHP и настроить Apache на папку `application/public` в папке проекта.

Если вам ничего не понятно, что написано в предыдущем абзаце, попытаюсь описать подробнее. Я умею конфигурировать Apache только под Windows, вот этим и поделюсь:

1. Откройте папку `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (Apache сюда ставится по умолчанию)
1. Откройте файл `httpd.conf` в текстовом редакторе (например, Notepad++)
1. Найдите строчку `DocumentRoot "какой-то путь"` - замените на `DocumentRoot "<путь_к_репозиторию>/application/public"`
1. Найдите строчку `<Directory "какой-то путь">` - замените на `<Directory "<путь_к_репозиторию>/application/public">`
1. Проверьте, что в файле существуют строчки, начинающиеся с `PHPIniDir` и `LoadModule php5_module`. Если их нет, то, вероятно, вы еще не установили PHP или установили его неправильно
1. Сохраните файл
1. Щелкните один раз левой кнопкой мыши по значку Apache в системном трее и нажмите Apache2.2 -> Restart
1. Проверьте, что веб-контент доступен в браузере. Например, файл `sample/app.js` должен быть доступен по адресу <http://localhost/sample/app.js>

# 4. Компиляция и запуск

Компиляция осуществляется из командной строки в директории `jwidget/build`.

Для компиляции отладочной версии запустите скрипт `debug.bat`/`debug.sh`/`php build.php debug`.

Для компиляции релизной версии запустите скрипт `release.bat`/`release.sh`/`php build.php release`.

Далее, перейдите по ссылке <http://localhost/> и у вас откроется веб-страница с формой.

# 5. Описание примера

Если вы скачали пример через Git, то можно легко посмотреть все отличия примера от самого jWidget SDK:

    cd sample
    git remote add jwsdk git://github.com/enepomnyaschih/jwsdk.git
    git fetch jwsdk
    git diff jwsdk/master --name-only

Вы увидите все файлы, относящиеся именно к данному примеру. Приведу их список:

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

Рассмотрим их по очереди.

## 5.1. application/.gitignore, jwidget/.gitignore

Вся папка `application` была создана в этом примере. В ней находится наше веб-приложение на PHP. Папка `jwidget` осталась в стороне в качестве вспомогательного приложения для сборки веб-приложения из командной строки.

Выходные файлы сборки будут создаваться в папке `application`, поэтому их нужно добавить в ignore-list.

**application/.gitignore**

    html
    public/build

**jwidget/.gitignore, удалены строки:**

    public/build
    public/pages

## 5.2. application/index.php

Домашняя страница <http://localhost/>. Производит перенаправление на страницу <http://localhost/sample.php>. То же самое можно сделать с помощью Apache RewriteRule, но такой способ проще.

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

Основная страница приложения. HTML-шаблон на основе PHP.

Обратите внимание на фрагмент `<?php include '../html/sample.html'; ?>` - это и есть связующее звено между PHP и jWidget SDK. Все остальное оформление страницы остается на усмотрение разработчика. Здесь вы вправе анализировать параметры запроса, проверять авторизацию, выполнять запросы к базе данных и пр. Только не стоит явно прописывать тэги `<link>` и `<script>` для подключения стилей и скриптов - оставьте эту работу jWidget SDK.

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

## 5.4. Другие файлы в папке application/public

Веб-контент, исходные стили и скрипты.

    application/public/sample/app.js
    application/public/sample/output.js
    application/public/sample/output/alert.js
    application/public/sample/output/console.js
    application/public/sample/output/document.js
    application/public/sample/styles.css
    application/public/thirdparty/jquery-1.7.1.js
    application/public/thirdparty/jquery-1.7.1.min.js

### 5.4.1. application/public/sample/app.js

Этот скрипт будет подключен к странице <http://localhost/sample.php>. Здесь выполняется инициализация приложения.

    /*
        Пакет "sample" зависит от пакетов jQuery и "sample/output".
        Значит они гарантированно уже подключены.
    */
    
    jQuery(function() {
        /*
            Поскольку используется шаблон страницы
            application/build/config/templates/sample.html, форма для ввода
            сообщения уже существует, а нам остается лишь показать ее и
            подписаться на событие "submit".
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

Этот скрипт стоит в самом начале пакета `sample/output` и предназначен только для того, чтобы объявить пространство имен.

    /*
        Мы создали файл лишь для того, чтобы объявить пространство имен.
        Но это нормально! jWidget SDK позаботится о производительности:
        объединит и сожмет все файлы вместе.
    */
    
    var Output = {};

### 5.4.3. application/public/sample/output/alert.js

Один из способов вывода сообщения.

    /*
        В соответствии с application/build/config/packages/sample/output.json,
        пространство имен Output уже существует, и нам лишь надо добавить
        туда элемент.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 5.4.4. application/public/sample/output/console.js

Еще один способ вывода сообщения.

    Output.console = function(message) {
        // В старых браузерах не существует объекта console
        if (window.console)
            console.log(message);
    }

### 5.4.5. application/public/sample/output/document.js

Еще один способ вывода сообщения.

    Output.document = function(message) {
        /*
            Пакет зависит от jQuery: он гарантированно подключен.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 5.4.6. application/public/sample/styles.css

Эти стили будут подключены к странице <http://localhost/sample.php>.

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

Обе версии файла jQuery.

## 5.5. jwidget/build/config.json

Это файл общей конфигурации jWidget SDK. Здесь изменен путь к папке веб-контента, а также место сохранения HTML-фрагментов.

    "publicPath" : "../../application/public",
    "pagesUrl"   : "../html"

## 5.6.1. jwidget/build/config/packages/sample.json, jwidget/build/config/packages/sample/output.json

Конфигурации пакетов.

### 5.6.1. sample.json

Основной пакет страницы <http://localhost/sample.php>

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

Массив "requires" содержит список зависимостей данного пакета. Так, если данный пакет подключен к некоторой странице, то все его зависимости будут подключены к странице выше него самого.

    "requires" : [
        "thirdparty/jquery.js|auto", // Подключить thirdparty/jquery.js в отладочной версии и thirdparty/jquery.min.js
                                     // в релизной
        
        "sample/output"              // Подключить пакет jwidget/build/config/packages/sample/output.json
    ]

Массив "resources" содержит список ресурсов, включенных в данных пакет. Здесь перечисляются JS и CSS файлы.

    "resources" : [
        "sample/styles.css", // Включить файл стилей jwidget/public/sample/styles.css
        "sample/app.js"      // Включить файл скриптов jwidget/public/sample/app.js
    ]

### 5.6.2. sample/output.json

В этот пакет выделены несколько классов приложения. Он тоже зависит от jQuery, но jWidget SDK не станет подключать его к странице примера дважды.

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

### Подробнее

* [Конфигурация пакетов](Документация-jWidget-SDK-0.3.-Конфигурация-пакетов)

## 5.7. jwidget/build/config/pages/sample.json

Файл конфигурации страницы <http://localhost/sample.php>.

    {
        "template" : "sources",
        "package"  : "sample"
    }

Поскольку мы отказываемся от первичного загрузчика jWidget SDK, для всех страниц необходимо выбрать шаблон `sources` (см. [Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)). Это значит, что на выходе мы получим не полноценную страницу, а лишь HTML-фрагмент для подключения стилей и скриптов.

Для данной страницы выбран корневой пакет скриптов/стилей `sample`.

### Подробнее

* [Конфигурация страниц](Документация-jWidget-SDK-0.3.-Конфигурация-страниц)

## 5.8.1. jwidget/public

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
