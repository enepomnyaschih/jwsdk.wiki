Данный пример опирается на [инструкцию по установке jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика). Он описывает, как можно без труда совместить jWidget SDK с таким серверным генератором HTML, как PHP.

Поскольку для работы примера необходим PHP, его демо-версия на GitHub Pages отсутствует.

[Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)

# 1. Скачать пример

Пример можно скачать со страницы [Downloads](https://github.com/enepomnyaschih/jwsdk-servlet/downloads) (Кнопка "Download as zip").

Распакуйте архив в произвольную папку на диске.

# 2. Установить jWidget SDK

Необходимо установить jWidget SDK по инструкции [Установка jWidget SDK](Установка-jWidget-SDK) (только шаги 1, 2 и 3).

# 3. Конфигурация веб-сервера

Здесь приводится пример конфигурации веб-сервера Apache.

Цели настройки:

* Включить PHP
* Установить DocumentRoot на папку `public`

То же самое по шагам:

1. Откройте папку `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (Apache сюда ставится по умолчанию)
1. Откройте файл `httpd.conf` в текстовом редакторе (например, Notepad++)
1. Найдите строчку `DocumentRoot "какой-то путь"` - замените на `DocumentRoot "<путь_к_репозиторию>/public"`
1. Найдите строчку `<Directory "какой-то путь">` - замените на `<Directory "<путь_к_репозиторию>/public">`
1. Проверьте, что в файле существуют строчки, начинающиеся с `PHPIniDir` и `LoadModule php5_module`. Если их нет, то переустановите PHP модуль для Apache
1. Сохраните файл
1. Щелкните один раз левой кнопкой мыши по значку Apache в системном трее и нажмите Apache2.2 -> Restart
1. Проверьте, что веб-контент доступен в браузере. Например, файл `sample/app.js` должен быть доступен по адресу <http://localhost/sample/app.js>

# 4. Запуск

Перейдите по ссылке <http://localhost/> и у вас откроется веб-страница с формой.

# 5. Описание примера

Проект создан по шаблону `project_template` в папке jWidget SDK. Рассмотрим здесь все отличия нашего проекта от этого шаблона.

## 5.1. .gitignore

Вместо полноценных страниц в папке `public/pages` будут создаваться HTML-фрагменты в папке `jwsdk-html`, поэтому нужно изменить ignore-list.

    -/public/pages
    +/jwsdk_html

## 5.2. public/index.php

Основная страница приложения. HTML-шаблон на основе PHP.

Обратите внимание на фрагмент `<?php include '../jwsdk-html/index.html'; ?>` - это и есть связующее звено между PHP и jWidget SDK. Все остальное оформление страницы остается на усмотрение разработчика. Здесь вы вправе анализировать параметры запроса, проверять авторизацию, выполнять запросы к базе данных и пр. Только не стоит явно прописывать тэги `<link>` и `<script>` для подключения стилей и скриптов - оставьте эту работу jWidget SDK.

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

## 5.3. Другие файлы в папке public

Веб-контент, исходные файлы проекта.

    public/sample/app.js
    public/sample/output.js
    public/sample/output/alert.js
    public/sample/output/console.js
    public/sample/output/document.js
    public/sample/styles.css
    public/thirdparty/jquery-1.7.1.js
    public/thirdparty/jquery-1.7.1.min.js

### 5.3.1. public/sample/app.js

Этот скрипт будет подключен к странице <http://localhost/>. Здесь выполняется инициализация приложения.

    /*
        Пакет "sample" зависит от пакетов jQuery и "sample/output".
        Значит они гарантированно уже подключены.
    */
    
    jQuery(function() {
        /*
            Поскольку используется шаблон страницы
            jwsdk-config/templates/sample.html, форма для ввода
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

### 5.3.2. public/sample/output.js

Этот скрипт стоит в самом начале пакета `sample/output` и предназначен только для того, чтобы объявить пространство имен.

    /*
        Мы создали файл лишь для того, чтобы объявить пространство имен.
        Но это нормально! jWidget SDK позаботится о производительности:
        объединит и сожмет все файлы вместе.
    */
    
    var Output = {};

### 5.3.3. public/sample/output/alert.js

Один из способов вывода сообщения.

    /*
        В соответствии с jwsdk-config/packages/sample/output.json,
        пространство имен Output уже существует, и нам лишь надо добавить
        туда элемент.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 5.3.4. public/sample/output/console.js

Еще один способ вывода сообщения.

    Output.console = function(message) {
        // В старых браузерах не существует объекта console
        if (window.console)
            console.log(message);
    }

### 5.3.5. public/sample/output/document.js

Еще один способ вывода сообщения.

    Output.document = function(message) {
        /*
            Пакет зависит от jQuery: он гарантированно подключен.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 5.3.6. public/sample/styles.css

Эти стили будут подключены к странице <http://localhost/>.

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

Обе версии файла jQuery.

## 5.4. jwsdk-config/config.json

Это файл общей конфигурации jWidget SDK. Здесь изменено место сохранения HTML-фрагментов.

    "pagesUrl" : "../jwsdk-html"

## 5.5. jwsdk-config/packages/sample.json, jwsdk-config/packages/sample/output.json

Конфигурации пакетов.

### 5.5.1. sample.json

Основной пакет страницы <http://localhost/index.php>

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
        
        "sample/output"              // Подключить пакет jwsdk-config/packages/sample/output.json
    ]

Массив "resources" содержит список ресурсов, включенных в данных пакет. Здесь перечисляются JS и CSS файлы.

    "resources" : [
        "sample/styles.css", // Включить файл стилей public/sample/styles.css
        "sample/app.js"      // Включить файл скриптов public/sample/app.js
    ]

### 5.5.2. sample/output.json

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

* [Конфигурация пакетов](Документация-jWidget-SDK-0.4.-Конфигурация-пакетов)

## 5.6. jwsdk-config/pages/index.json

Файл конфигурации страницы <http://localhost/index.php>.

    {
        "template" : "sources",
        "package"  : "sample"
    }

Поскольку мы отказываемся от первичного загрузчика jWidget SDK, для всех страниц необходимо выбрать шаблон `sources` (см. [Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)). Это значит, что на выходе мы получим не полноценную страницу, а лишь HTML-фрагмент для подключения стилей и скриптов.

Для данной страницы выбран корневой пакет скриптов/стилей `sample`.

### Подробнее

* [Конфигурация страниц](Документация-jWidget-SDK-0.4.-Конфигурация-страниц)

# 6. Что еще мы можем увидеть в результате компиляции?

Все файлы и папки, перечисленные в этом пункте, создаются автоматически в процессе сборки приложения и включены в `application/.gitignore` и `.gitignore`.

## 6.1. build.log, yui.log

Логи компиляции. В первый лог дублируются сообщения, выводимые в консоль. Здесь вы можете найти даты компиляции, информацию о ходе компиляции, а также сообщения обо всех возникавших ошибках. Во второй лог попадают ошибки YUICompressor'а. Если такая ошибка произойдет, вы увидите ссылку сюда в основном логе.

## 6.2. jwsdk-config/temp/buildcache.json

Сюда jWidget SDK сохраняет информацию о последней релизной сборке. Благодаря этому пакет не сжимается второй раз, если в нем не было никаких изменений.

## 6.3. jwsdk-config/temp/merge

Вспомогательная папка. Здесь создаются промежуточные файлы релизной сборки. Каждый такой файл - это объединение всех исходных скриптов соответствующего пакета. Эти файлы впоследствии подвергаются сжатию YUICompressor'ом.

## 6.4. public/build/packages

Здесь создаются сжатые скрипты и стили пакетов. После релизной сборки вы найдете здесь несколько маленьких файлов: `sample.min.css`, `sample.min.js` и `sample/output.min.js`.

## 6.5. jwsdk-html

Конечный пункт процесса компиляции. Здесь вы найдете полученные на выходе HTML-фрагменты для подключения стилей/скриптов. Объем фрагмента зависит от режима компиляции. То есть в результате запуска `debug` и `release` в этой папке будут получаться разные HTML-файлы.

### Подробнее

* [Выходные файлы компиляции](Документация-jWidget-SDK-0.4.-Выходные-файлы-компиляции)

# 7. Заключение

В данном примере я попытался максимально подробно показать, как легко и эффективно jWidget SDK совмещается с серверными генераторами HTML, такими как PHP, JSP, ASP.Net и пр. Попробуйте создать свой проект по аналогии!

# Далее:

[Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)
