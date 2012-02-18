[<< На главную](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-jWidget-SDK%3F)

Предлагаю вашему вниманию максимально простой пример использования jWidget SDK. Демо-версия на GitHub Pages: <http://enepomnyaschih.github.com/jwsdk-sample>.

# 1. Подготовка к установке 

Для работы примера необходимы следующие программы:

* PHP 5.2.9+
* Apache 2.2+
* JRE 7+

# 2. Что еще нужно скачать?

## 2.1. Исходный код примера

Скачайте и распакуйте последнюю версию примера со страницы GitHub: <https://github.com/enepomnyaschih/jwsdk-sample/tags>. Должна получиться папка `jwidget`.

Если вы умеете работать с Git, то можно выкачать копию проекта <https://github.com/enepomnyaschih/jwsdk-sample>.

## 2.2. YUICompressor

Сходите на сайт <http://yuilibrary.com/download/yuicompressor/> и скачайте последнюю версию YUICompressor'а.

Переименуйте файл `yuicompressor-x.x.x.jar` в `yuicompressor.jar` и поместите его в папку `jwidget/build`

# 3. Конфигурация Apache

В двух словах: нужно включить `mod_rewrite`, настроить Apache на папку `jwidget/public` и разрешить `.htaccess`.

Если вам ничего не понятно, что написано в предыдущем абзаце, попытаюсь описать подробнее. Я умею конфигурировать Apache только под Windows, вот этим и поделюсь:

1. Откройте папку `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (Apache сюда ставится по умолчанию)
1. Откройте файл `httpd.conf` в текстовом редакторе (например, Notepad++)
1. Найдите строчку `#LoadModule rewrite_module modules/mod_rewrite.so` - уберите слева решетку
1. Найдите строчку `DocumentRoot "какой-то путь"` - замените на `DocumentRoot "<путь_к_репозиторию>/jwidget/public"`
1. Найдите строчку `<Directory "какой-то путь">` - замените на `<Directory "<путь_к_репозиторию>/jwidget/public">`
1. В этом же фрагменте `<Directory>` найдите строчку `AllowOverride None` - замените на `AllowOverride All`
1. Сохраните файл
1. Щелкните один раз левой кнопкой мыши по значку Apache в системном трее и нажмите Apache2.2 -> Restart
1. Попробуйте открыть в браузере `http://localhost/sample/app.js` - должен открыться один из исходных файлов

# 4. Компиляция и запуск

Компиляция осуществляется из директории `jwidget/build`.

Для компиляции отладочной версии запустите скрипт `debug.bat`/`debug.sh`. Если возникнет ошибка, вы увидите ее в консоли и в файле `build.log`.

Для компиляции релизной версии запустите скрипт `release.bat`/`release.sh`. Если возникнет ошибка, вы увидите ее в консоли и в файле `build.log` или `yui.log`.

Далее, введите в адресной строке браузера `http://localhost/sample` и у вас откроется веб-страница с формой.

# 5. Исходные коды примера

Если вы выкачаете исходный код примера и решите посмотреть разницу с репозиторием jWidget SDK:

    cd jwsdksample
    git clone git://github.com/enepomnyaschih/jwsdk-sample.git .
    git remote add jwsdk git://github.com/enepomnyaschih/jwsdk.git
    git fetch jwsdk
    git diff jwsdk/master --name-only

то увидите все файлы, относящиеся именно к данному примеру. Приведу их список:

    jwidget/build/config.json
    jwidget/build/config/includes/sample.json
    jwidget/build/config/jslists/sample-app.jslist
    jwidget/build/config/jslists/sample-base.jslist
    jwidget/build/config/modes/common.json
    jwidget/build/config/modes/debug.json
    jwidget/build/config/modes/release.json
    jwidget/build/config/pages/index.json
    jwidget/build/config/pages/sample.json
    jwidget/build/config/services/googleAnalytics.html
    jwidget/build/config/templates/sample.html
    jwidget/public/.htaccess
    jwidget/public/sample/app.css
    jwidget/public/sample/app.js
    jwidget/public/sample/base.css
    jwidget/public/sample/output.js
    jwidget/public/sample/output/alert.js
    jwidget/public/sample/output/console.js
    jwidget/public/sample/output/document.js
    jwidget/public/thirdparty/jquery-1.7.1.js
    jwidget/public/thirdparty/jquery-1.7.1.min.js

Рассмотрим их по очереди.

## 5.1. jwidget/build/config.json

Этот файл - точная копия `jwidget/build/config.json.template`. Тот файл сохранен с расширением template во избежание конфликтов при обновлении версии jWidget SDK. jWidget SDK использует файл `config.json`, который с большой долей вероятности в вашем конкретном приложении будет меняться, поэтому в репозитории jwsdk вместо него лежит файл `config.json.template`.

### Подробнее

* [Общая конфигурация](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9E%D0%B1%D1%89%D0%B0%D1%8F-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F)

## 5.2. jwidget/build/config/includes/sample.json

Пример файла базовой конфигурации страниц:

    {
        "base": "includes/base", // наследуемся от другого базового файла "base.json"
        
        "css": [
            "sample/base.css" // этот файл стилей будет подключен к странице
        ],
        
        "js": [
            "thirdparty/jquery-1.7.1.js|auto", // в зависимости от режима компиляции,
                                               // будет подключен jquery-1.7.1.js или jquery-1.7.1.min.js
            
            "sample-base" // будет подключен JS-список "sample-base.jslist"
        ]
    }

### Подробнее

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## 5.3. jwidget/build/config/jslists/sample-app.jslist, jwidget/build/config/jslists/sample-base.jslist

Примеры JS-списков.

### 5.3.1. sample-app.jslist

Предполагается, что эти скрипты будут подключены к странице `http://localhost/sample`

    sample/app.js

### 5.3.2. sample-base.jslist

Предполагается, что эти скрипты будут подключены ко всем страницам.

    sample/output.js
    sample/output/alert.js
    sample/output/console.js
    sample/output/document.js

### Подробнее

* [Конфигурация JS-списков](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-JS-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%B2)

## 5.4. jwidget/build/config/modes/common.json, jwidget/build/config/modes/debug.json, jwidget/build/config/modes/release.json

Эти файлы получены копированием папки `modes.template` в `modes` (по аналогии с 5.1). Здесь описываются внешние сервисы и параметры для подстановки в HTML-шаблон. В эти файлы внесены некоторые изменения.

### 5.4.1. common.json

Общие параметры для обоих режимов компиляции.

    {
        "services": {
        },
        
        "custom": {
            "xUaCompatible": "IE=9"  // определяем переменную для подстановки в HTML-шаблон
        }
    }

### 5.4.2. debug.json

Параметры для отладочного режима компиляции. Здесь без изменений.

    {
        "services": {
        },
        
        "custom": {
        }
    }

### 5.4.3. release.json

Параметры для релизного режима компиляции.

    {
        "services": {
            "googleAnalytics": true  // будет подключен внешний сервис Google Analytics
        },
        
        "custom": {
        }
    }

### Подробнее

* [Режимы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

## 5.5. jwidget/build/config/pages/index.json, jwidget/build/config/pages/sample.json

Файлы конфигурации страниц.

### 5.5.1. index.json

Файл конфигурации страницы `http://localhost`. Эта страница просто осуществляет перенаправление на страницу `http://localhost/sample`.

    {
        "base": "includes/redirect",
        
        "custom": {
            "redirect": "/sample"
        }
    }

### 5.5.2. sample.json

Файл конфигурации страницы `http://localhost/sample`.

    {
        "base": "includes/sample", // наследуемся от базового файла конфигурации "sample.json", см. 5.2.
        
        "template": "sample", // выбираем HTML-шаблон "sample.html"
        
        "title": "Sample jWidget SDK based application", // задаем заголовок страницы
        
        "css": [
            "sample/app.css"  // добавляем файл стилей
        ],
        
        "js": [
            "sample-app"  // добавляем JS-список
        ]
    }

### Подробнее

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## 5.6. jwidget/build/config/services/googleAnalytics.html

Файл для подключения внешнего сервиса Google Analytics. Этот скрипт будет добавлен в конец тега `<body>` при релизной компиляции.

    <script type="text/javascript">
        var _gaq = _gaq || [];
        _gaq.push(['_setAccount', 'UA-XXXXXXX-X']);
        _gaq.push(['_trackPageview']);
        (function() {
            var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
            ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
            var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
        })();
    </script>

### Подробнее

* [Конфигурация внешних сервисов](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B2%D0%BD%D0%B5%D1%88%D0%BD%D0%B8%D1%85-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2)

## 5.7. jwidget/build/config/templates/sample.html

Файл HTML-шаблона, используемого нашими страницами. В шаблоне присутствуют следующие переменные:

* ${xUaCompatible} - custom-переменная, объявленная в файле `jwidget/build/config/modes/common.json` (см. 5.4.1)
* ${title} - специальная переменная: заголовок, объявленный в конфигурации страницы (см. 5.5)
* ${sources} - специальная переменная: список тегов `<link>` и `<script>` для подключения всех CSS и JS файлов, объявленных в конфигурации страницы (см. 5.2 и 5.5)
* ${services} - специальная переменная: скрипты внешних сервисов, объявленных в конфигурациях режима компиляции и страницы (см. 5.4.3)

Содержимое файла:

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <meta http-equiv="X-UA-Compatible" content="${xUaCompatible}" />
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
            
            <a href="https://github.com/enepomnyaschih/jwsdk/wiki/%D0%9F%D0%BE%D0%B4%D1%80%D0%BE%D0%B1%D0%BD%D1%8B%D0%B9-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-jWidget-SDK">Sample explaination in details</a>
    ${services}
        </body>
    </html>

### Подробнее

* [Шаблоны страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## 5.8. jwidget/public/.htaccess

Этот файл - точная копия `jwidget/public/.htaccess.template` (по аналогии с 5.1). Благодаря этому файлу, упрощается доступ к нашим HTML-страницам.

Вместо `http://localhost/pages/sample.html` мы вводим `http://localhost/sample`.

Содержимое файла может быть понятно только мастерам конфигурации Apache. Его помог для меня составить [Иван Сунгуров](https://github.com/isungurov), за что ему спасибо:

    RewriteEngine On
    
    RewriteRule ^$ /index
    RewriteRule ^([^\.]*[^/])/?$ /pages/$1.html

### Подробнее

* [Первичный загрузчик](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9F%D0%B5%D1%80%D0%B2%D0%B8%D1%87%D0%BD%D1%8B%D0%B9-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D1%87%D0%B8%D0%BA)

## 5.9. jwidget/public/sample/app.css, jwidget/public/sample/app.js, jwidget/public/sample/base.css, jwidget/public/sample/output.js, jwidget/public/sample/output/alert.js, jwidget/public/sample/output/console.js, jwidget/public/sample/output/document.js, jwidget/public/thirdparty/jquery-1.7.1.js, jwidget/public/thirdparty/jquery-1.7.1.min.js

Веб-контент, исходные файлы проекта.

### 5.9.1. jwidget/public/sample/app.css

Эти стили будут подключены к странице `http://localhost/sample` (см. 5.5).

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

### 5.9.2. jwidget/public/sample/app.js

Этот скрипт будет подключен к странице `http://localhost/sample` (см. 5.3.1 и 5.5). Здесь выполняется инициализация приложения.

    /*
        Поскольку страница унаследована от jwidget/build/config/includes/sample.json,
        то jQuery и пространство имен Output уже гарантированно подключены.
    */
    
    jQuery(function() {
        /*
            Поскольку мы используем HTML-шаблон jwidget/build/config/templates/sample.html,
            то форма для ввода сообщения (message) уже существует, и нам остается лишь
            показать ее и подписаться на submit.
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

### 5.9.3. jwidget/public/sample/base.css

Эти стили будут подключены ко всем страницам (см. 5.2).

    .message
    {
        background-color: lightgray;
        font-family: monospace;
        font-weight: bold;
    }

### 5.9.4. jwidget/public/sample/output.js

Этот скрипт будет подключен ко всем страницам (см. 5.2 и 5.3.2).

    /*
        Мы создали файл лишь для того, чтобы объявить пространство имен.
        Но это нормально! jWidget SDK позаботится о производительности:
        объединит и сожмет все файлы вместе.
    */
    
    var Output = {};

### 5.9.5. jwidget/public/sample/output/alert.js

Этот скрипт будет подключен ко всем страницам (см. 5.2 и 5.3.2).

    /*
        В соответствии с jwidget/build/config/jslists/sample-base.jslist,
        пространство имен Output уже существует, и нам лишь надо добавить
        туда элемент.
    */
    
    Output.alert = function(message) {
        alert(message);
    };

### 5.9.6. jwidget/public/sample/output/console.js

Этот скрипт будет подключен ко всем страницам (см. 5.2 и 5.3.2).

    Output.console = function(message) {
        // В старых браузерах не существует объекта console
        if (window.console)
            console.log(message);
    }

### 5.9.7. jwidget/public/sample/output/document.js

Этот скрипт будет подключен ко всем страницам (см. 5.2 и 5.3.2).

    Output.document = function(message) {
        /*
            Поскольку страница унаследована от jwidget/build/config/includes/sample.json
            то jQuery гарантированно подключен.
        */
        
        jQuery(document.body).append('<div class="message">' + message + '</div>');
    }

### 5.9.8. jwidget/public/thirdparty/jquery-1.7.1.js, jwidget/public/thirdparty/jquery-1.7.1.min.js

Обе версии файла jQuery

# 6. Что еще мы можем увидеть в результате компиляции?

На мой взгляд, самый интересный пункт. Столько всего полезного можно найти, заглянув в файл `jwidget/.gitignore`! Вы увидите там следующие файлы и папки:

    build/yuicompressor.jar
    build/build.log
    build/yui.log
    build/temp
    public/build
    public/pages

Рассмотрим каждый из них поподробнее.

## 6.1. build/yuicompressor.jar

Тот самый YUICompressor, который вы скачали в пункте 2.2. Почему он в gitignore? Потому что это тяжелый бинарный файл. Если вам не жалко места в репозитории - удалите его из gitignore.

## 6.2. build/build.log, build/yui.log

Логи компиляции. В первый лог дублируются сообщения, выводимые в консоль. Здесь вы можете найти даты компиляции, информацию о ходе компиляции, а также сообщения обо всех возникавших ошибках. Во второй лог попадают ошибки YUICompressor'а. Если такая ошибка произойдет, вы увидите ссылку сюда в основном логе.

## 6.3. build/temp

Вспомогательная папка. Здесь создаются промежуточные файлы. Каждый такой файл - это объединение всех исходных скриптов соответствующего JS-списка. Эти файлы впоследствии подвергаются сжатию YUICompressor'ом.

## 6.4. public/build

А сюда попадают эти файлы после сжатия. Здесь вы увидите 2 маленьких милых файла: sample-app.min.js и sample-base.min.js. Несложно догадаться, каково их предназначение.

## 6.5. public/pages

Конечный пункт процесса компиляции. Здесь вы увидите полученные на выходе HTML-страницы. Вид страницы зависит от режима компиляции. То есть в результате запуска `debug.bat` и `release.bat` в этой папке будут получаться разные HTML-файлы.

### Подробнее

* [Выходные файлы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%92%D1%8B%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

# 7. Заключение

В данном примере я попытался максимально подробно описать все детали проекта на платформе jWidget SDK. Попробуйте создать свой проект по аналогии! Если все еще что-то непонятно, есть какие-то вопросы, или что-то не работает - пишите мне через GitHub.
