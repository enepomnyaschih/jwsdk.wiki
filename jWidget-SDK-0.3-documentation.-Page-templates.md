[<< jWidget SDK 0.3 documentation](jWidget-SDK-0.3-documentation)

The main goal of building a project based on jWidget SDK is a creation of HTML-files for your application pages, or HTML-fragments for JS and CSS files attachment. You must select a template for every application page. Templates are located in a folder `jwidget/build/config/templates`. Standard jWidget SDK download contains next templates:

* `base` - HTML5 page template, compatible with [native bootstrap](jWidget-SDK-0.3-documentation.-Native-bootstrap)
* `redirect` - template for redirection to specific URL
* `sources` - template of HTML-fragment for page JS and CSS-files attachment, compatible with [arbitrary foreign bootstrap](jWidget-SDK-setup-without-bootstrap)

Template is attached to a page via `template` parameter of [page config](jWidget-SDK-0.3-documentation.-Pages-config):

    {
        "template" : "sample/base", // Select template jwidget/build/config/templates/sample/base.html
        ...
    }

Developer can create own arbitrary templates. Here is an example of such template:

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <title>${title}</title>
    ${sources}
        </head>
        <body>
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

jWidget SDK HTML-template is a simple HTML-file containing special tags "${...}". There are multiple kinds of these tags:

* `${sources}` - insert `<link>` and `<script>` tags list to attach all CSS and JS files of this page
* `${xxxx}` - insert a variable from [page config](jWidget-SDK-0.3-documentation.-Pages-config)
* `${+xxxx}` - insert another template
* `${?xxxx}` - selective insertion tag

# HTML-template tags

## ${sources}

This variable is expanded into list of `<link>` and `<script>` tags to attach all CSS and JS files defined in [page config](jWidget-SDK-0.3-documentation.-Pages-config). Considering build mode, different JS and CSS-files are attached to the page:

* In debug mode, all source JS and CSS-files of the page are attached
* In release mode, compressed MIN.JS/CSS-files of the page are attached

Source JS and CSS-files are listed in [config of packages](jWidget-SDK-0.3-documentation.-Package-config) attached to a page.

Parameter `timestamp` is appended to URLs of all files, and it is equal to the last modification date of corresponding file. This parameter prevents taking of old file version from browser cache.

Every script is attached in universal UTF-8 encoding.

Sample of an expanded fragment in result of debug build:

            <link rel="stylesheet" type="text/css" href="/sample/base.css?timestamp=1327224602" />
            <link rel="stylesheet" type="text/css" href="/sample/app.css?timestamp=1327224602" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/alert.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/console.js?timestamp=1327245392"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/document.js?timestamp=1327245421"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/app.js?timestamp=1327224602"></script>

The next fragment can be generated in result of release build:

            <link rel="stylesheet" type="text/css" href="/build/packages/sample-base.min.css?timestamp=1327941419" />
            <link rel="stylesheet" type="text/css" href="/build/packages/sample-app.min.css?timestamp=1327941419" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.min.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/build/packages/sample-base.min.js?timestamp=1327941419"></script>
            <script type="text/javascript" charset="utf-8" src="/build/packages/sample-app.min.js?timestamp=1327941417"></script>

### More

* [Packages config](jWidget-SDK-0.3-documentation.-Packages-config)
* [Pages config](jWidget-SDK-0.3-documentation.-Pages-config)

## Custom variables ${xxxx}

Besides special variable `${sources}`, page template can contain arbitrary custom variables. Such variables must be defined in page config. Example:

**Template fragment**

    <div class="link-box">
        <a href="${href}>${text}</a>
    </div>

**Page config**

    {
        ...
        "href" : "http://google.com",
        "text" : "Google!",
        ...
    }

**The next fragment of HTML-page will be generated in result of build**

    <div class="link-box">
        <a href="http://google.com">Google!</a>
    </div>

### More

* [Pages config](jWidget-SDK-0.3-documentation.-Pages-config)

## Template inclusion ${+xxxx}

Any tag `${+some-template}` in template will be expanded into contents of another template `some-template`. All tags inside template `some-template` will be correctly handled and expanded into corresponding HTML-fragments.

This feature can help to prevent HTML-template parts copying.

## Selective inclusion ${?xxxx}

If a fragment is wrapped into tags `${?debug} ... ${?end}`, it will be included into page output HTML file in debug mode only.

If a fragment is wrapped into tags `${?release} ... ${?end}`, it will be included into page output HTML file in release mode only.

This feature can help to add some meta information and attach external services to the page in a single project build mode only.

# Standard templates description

## base

Base templateОсновной шаблон, подходящий для большинства страниц, разработанных по архитектуре JS + AJAX. Формат документа - HTML5. Перечислены основные метатеги, задан заголовок страницы и встроены скрипты. Тэг `<body>` пуст. Требуется только одна пользовательская переменная `title`. В шаблоне обозначены места, куда вы могли бы добавить свою метаинформацию и внешние сервисы для подключения в релизном режиме сборки.

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <meta http-equiv="X-UA-Compatible" content="IE=9" />
            
            ${?release}
            <!-- Insert production meta tags here -->
            ${?end}
            
            <title>${title}</title>
    ${sources}
        </head>
        <body>
            ${?release}
            <!-- Insert external services here -->
            ${?end}
        </body>
    </html>

## redirect

Шаблон для страницы автоматического перенаправления на заданный URL. Для работы требуется только одна пользовательская переменная `redirect`. Поскольку шаблон опирается на JavaScript, для оптимизации сайта вместо этого более предпочтительно пользоваться перенаправлениями веб-сервера (например, Apache rewrite rules).

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <meta http-equiv="X-UA-Compatible" content="IE=9" />
            <script type="text/javascript" charset="utf-8">
                location.href = "${redirect}";
            </script>
        </head>
        <body>
        </body>
    </html>

## sources

Выходной HTML-файл будет содержать только фрагмент HTML-кода для подключения JS и CSS-файлов данной страницы. Этот шаблон очень удобно использовать в том случае, если вы отказываетесь от первичного загрузчика jWidget SDK в пользу серверных динамических шаблонных генераторов HTML. Так выглядит этот шаблон:

    ${sources}

### Подробнее

* [Установка jWidget SDK без первичного загрузчика](Установка-jWidget-SDK-без-первичного-загрузчика)

# Заключение

HTML-шаблоны jWidget SDK очень просты и не поддерживают продвинутых возможностей современных HTML-шаблонных движков, потому что сложная серверная генерация HTML не является задачей jWidget SDK. В современном веб-программировании все большую популярность приобретает архитектура JS + AJAX + WebService, которая предполагает полную динамическую генерацию HTML-содержимого страницы на стороне клиента. В большинстве случаев, для такой архитектуры шаблона `base` вполне достаточно: раздел `<head>` включает основные заголовки страницы, а `<body>` либо пуст, либо содержит простые скрипты внешних сервисов.
