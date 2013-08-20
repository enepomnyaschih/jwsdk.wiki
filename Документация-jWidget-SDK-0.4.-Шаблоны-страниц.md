[<< Документация jWidget SDK 0.4](Документация-jWidget-SDK-0.4)

Конечная цель сборки приложения на основе jWidget SDK - это создание HTML-файлов страниц приложения или HTML-фрагментов для подключения JS и CSS-файлов. Для каждой страницы приложения необходимо выбрать шаблон. Шаблоны находятся в папке `jwsdk-config/templates`. В стандартную поставку включены следующие шаблоны страниц:

* `base` - шаблон страницы HTML5, совместимый с [первичным загрузчиком](Документация-jWidget-SDK-0.4.-Первичный-загрузчик)
* `redirect` - шаблон для перенаправления на указанный URL
* `sources` - шаблон HTML-фрагмента для подключения JS и CSS-файлов страницы, совместимый с [произвольным внешним загрузчиком](Установка-jWidget-SDK-без-первичного-загрузчика)

Шаблон подключается к странице путем установки параметра `template` в [конфигурации страницы](Документация-jWidget-SDK-0.4.-Конфигурация-страниц):

    {
        "template" : "sample/base", // Подключаем шаблон jwsdk-config/templates/sample/base.html
        ...
    }

Разработчик может создавать свои собственные произвольные шаблоны. Пример такого шаблона:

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
            
            <a href="https://github.com/enepomnyaschih/jwsdk/wiki/Пример-с-первичным-загрузчиком">Sample explaination in details</a>
        </body>
    </html>

HTML-шаблон jWidget SDK - это обычный HTML-файл со специальными тэгами вида ${...}. Эти тэги бывают нескольких типов:

* `${sources}` - вставить список тэгов `<link>` и `<script>` для подключения всех CSS и JS файлов данной страницы
* `${js}` - вставить только список тэгов `<script>` для подключения всех JS файлов данной страницы
* `${css}` - вставить только список тэгов `<link>` для подключения всех CSS файлов данной страницы
* `${xxxx}` - вставить значение переменной из [конфигурации страницы](Документация-jWidget-SDK-0.4.-Конфигурация-страниц)
* `${+xxxx}` - вставить другой шаблон
* `${?xxxx}` - тэг выборочной вставки

# Тэги HTML-шаблона

## ${sources}

Эта переменная раскрывается в список тегов `<link>` и `<script>` для подключения всех CSS и JS файлов, объявленных в [конфигурации страницы](Документация-jWidget-SDK-0.4.-Конфигурация-страниц). В зависимости от режима компиляции, получаются разные списки JS и CSS-файлов:

* В отладочном режиме компиляции перечисляются все исходные JS и CSS-файлы страницы
* В релизном режиме компиляции перечисляются сгенерированные MIN.JS/CSS-файлы страницы

Исходные JS и CSS-файлы перечисляются в [конфигурации пакетов](Документация-jWidget-SDK-0.4.-Конфигурация-пакетов), подключенных к странице.

В каждой ссылке на нужные файлы автоматически указывается параметр `timestamp`, равный дате последнего изменения этого файла. Этот параметр предупреждает извлечение устаревшей версии файла из браузерного кеша.

Для каждого скрипта указана универсальная кодировка UTF-8.

Пример раскрытого фрагмента в результате отладочной компиляции:

            <link rel="stylesheet" type="text/css" href="/sample/base.css?timestamp=1327224602" />
            <link rel="stylesheet" type="text/css" href="/sample/app.css?timestamp=1327224602" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/alert.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/console.js?timestamp=1327245392"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/document.js?timestamp=1327245421"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/app.js?timestamp=1327224602"></script>

Такой подобный фрагмент может получиться в результате релизной компиляции:

            <link rel="stylesheet" type="text/css" href="/build/packages/sample-base.min.css?timestamp=1327941419" />
            <link rel="stylesheet" type="text/css" href="/build/packages/sample-app.min.css?timestamp=1327941419" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.min.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/build/packages/sample-base.min.js?timestamp=1327941419"></script>
            <script type="text/javascript" charset="utf-8" src="/build/packages/sample-app.min.js?timestamp=1327941417"></script>

### Подробнее

* [Конфигурация пакетов](Документация-jWidget-SDK-0.4.-Конфигурация-пакетов)
* [Конфигурация страниц](Документация-jWidget-SDK-0.4.-Конфигурация-страниц)

## ${js}

Эта переменная раскрывается в список тегов `<script>` для подключения всех JS файлов, объявленных в [конфигурации страницы](Документация-jWidget-SDK-0.4.-Конфигурация-страниц). Подробнее, смотрите `${sources}`.

## ${css}

Эта переменная раскрывается в список тегов `<link>` для подключения всех CSS файлов, объявленных в [конфигурации страницы](Документация-jWidget-SDK-0.4.-Конфигурация-страниц). Подробнее, смотрите `${sources}`.

## Пользовательские переменные ${xxxx}

Кроме специальной переменной `${sources}`, в шаблоне страницы могут присутствовать произвольные пользовательские переменные. Такие переменные должны быть объявлены в  конфигурации страницы. Пример:

**Фрагмент шаблона**

    <div class="link-box">
        <a href="${href}>${text}</a>
    </div>

**Конфигурация страницы**

    {
        ...
        "href" : "http://google.com",
        "text" : "Google!",
        ...
    }

**В результате компиляции получится следующий фрагмент HTML-страницы**

    <div class="link-box">
        <a href="http://google.com">Google!</a>
    </div>

### Подробнее

* [Конфигурация страниц](Документация-jWidget-SDK-0.4.-Конфигурация-страниц)

## Включение шаблона ${+xxxx}

Всякий тэг `${+some-template}` в шаблоне будет раскрыт в содержимое другого шаблона `some-template`. Все тэги внутри шаблона `some-template` будут точно так же корректно обработаны и раскрыты в соответствующие HTML-фрагменты.

Эта возможность предназначена для предотвращения копирования одинаковых частей разных HTML-шаблонов.

## Выборочное включение ${?xxxx}

Фрагмент, обернутый в пару тэгов `${?debug} ... ${?end}` будет включен в выходной файл HTML-страницы только в результате отладочной сборки проекта.

Фрагмент, обернутый в пару тэгов `${?release} ... ${?end}` будет включен в выходной файл HTML-страницы только в результате релизной сборки проекта.

Эта возможность предназначена для добавления метаинформации и подключения внешних сервисов на страницу только в одном режиме сборки проекта.

# Описание стандартных шаблонов

## base

Основной шаблон, подходящий для большинства страниц, разработанных по архитектуре JS + AJAX. Формат документа - HTML5. Перечислены основные метатеги, задан заголовок страницы и встроены скрипты. Тэг `<body>` пуст. Требуется только одна пользовательская переменная `title`. В шаблоне обозначены места, куда вы могли бы добавить свою метаинформацию и внешние сервисы для подключения в релизном режиме сборки.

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
