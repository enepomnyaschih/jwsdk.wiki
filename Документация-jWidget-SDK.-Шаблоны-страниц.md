[<< Документация jWidget SDK](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK)

Сразу,

**Замечание:** Если вы используете PHP, JSP или иной серверный динамический генератор HTML-кода, или хотите использовать свой шаблонный движок, то вам сюда: [Совмещение jWidget SDK с PHP и пр. серверными генераторами HTML](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A1%D0%BE%D0%B2%D0%BC%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-jWidget-SDK-%D1%81-PHP-%D0%B8-%D0%BF%D1%80.-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BD%D1%8B%D0%BC%D0%B8-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0%D0%BC%D0%B8-HTML).

Одна из целей компиляции приложения на основе jWidget SDK - это создание HTML-файлов страниц приложения. Страницы, генерируемые jWidget SDK, доступны по URL `http://localhost/<путь_без_расширения>`. Всякий такой URL будет трактоваться первичным загрузчиком jWidget SDK как веб-страница, поэтому все файлы веб-контента (скрипты, стили, картинки) обязательно должны иметь расширение.

HTML-файлы создаются в папке `jwidget/public/pages`, и строятся по HTML-шаблонам, задаваемым пользователем. Шаблоны находятся в папке `jwidget/build/config/templates` и имеют расширение HTML. Шаблон подключается к странице путем установки параметра `template` в конфигурации страницы:

    {
        ...
        
        "template" : "sample", // Подключаем шаблон jwidget/build/config/templates/sample.html
        
        ...
    }

В стандартную поставку jWidget SDK по умолчанию включено 4 шаблона:

* base - основной шаблон, подходящий для большинства страниц, разработанных по архитектуре JS + AJAX
* redirect - шаблон для страницы автоматического перенаправления на заданный URL
* sources - фрагмент HTML-кода для подключения скриптов данной страницы
* services - фрагмент HTML-кода для подключения внешних сервисов данной страницы

Другой пример HTML-шаблона:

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
    ${services}
        </body>
    </html>

HTML-шаблон jWidget SDK - это обычный HTML-файл со вставками вида ${xxxx}. Эти вставки называются переменными шаблона и во время компиляции заменяются на определенные фрагменты HTML-кода. В данном примере присутствуют следующие переменные:

* ${xUaCompatible} - пользовательская переменная, объявленная либо в конфигурации режима компиляции, либо в конфигурации страницы
* ${title} - специальная переменная: заголовок, объявленный в конфигурации страницы
* ${sources} - специальная переменная: список тегов `<link>` и `<script>` для подключения всех CSS и JS файлов, объявленных в конфигурации страницы
* ${services} - специальная переменная: скрипты внешних сервисов, объявленных в конфигурациях режима компиляции и страницы

### Подробнее

* [Выходные файлы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%92%D1%8B%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

# Переменные HTML-шаблона

## ${sources}

Эта переменная раскрывается в список тегов `<link>` и `<script>` для подключения всех CSS и JS файлов, объявленных в конфигурации страницы. В зависимости от режима компиляции, получаются разные списки JS-файлов:

* В отладочном режиме компиляции перечисляются все исходные JS-файлы страницы
* В релизном режиме компиляции перечисляются сгенерированные MIN.JS-файлы страницы

Исходные CSS и JS-файлы перечисляются в конфигурации страницы. Большинство JS-файлов должны быть распределены по JS-спискам для лучшей оптимизации.

В каждой ссылке на нужные файлы автоматически указывается параметр `timestamp`, равный дате последнего изменения этого файла. Этот параметр предупреждает извлечение устаревшей версии файла из браузерного кеша.

Для каждого скрипта указана универсальная кодировка UTF-8. Прошел уже тот век, когда приходилось париться с OEM 866, KOI8-R, Windows-1251 и пр. инвалидами.

Пример раскрытого фрагмента в результате отладочной компиляции:

            <link rel="stylesheet" type="text/css" href="/sample/base.css?timestamp=1327224602" />
            <link rel="stylesheet" type="text/css" href="/sample/app.css?timestamp=1327224602" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/alert.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/console.js?timestamp=1327245392"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/document.js?timestamp=1327245421"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/app.js?timestamp=1327224602"></script>

Тот же фрагмент в результате релизной компиляции:

            <link rel="stylesheet" type="text/css" href="/sample/base.css?timestamp=1327224602" />
            <link rel="stylesheet" type="text/css" href="/sample/app.css?timestamp=1327224602" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.min.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/build/sample-base.min.js?timestamp=1327941419"></script>
            <script type="text/javascript" charset="utf-8" src="/build/sample-app.min.js?timestamp=1327941417"></script>

**Замечание:** для красоты, выбран второй уровень табуляции. Это обосновано тем, что обычно исходные файлы перечисляются в разделе `<html> -> <head>`.

### Подробнее

* [Режимы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)
* [Конфигурация JS-списков](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-JS-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%B2)
* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## ${services}

Эта переменная раскрывается в скрипты внешних сервисов, подключенных к странице.

### Подробнее

* [Конфигурация внешних сервисов](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B2%D0%BD%D0%B5%D1%88%D0%BD%D0%B8%D1%85-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2)

## ${title}

Эта переменная раскрывается в значение параметра `title` конфигурации страницы.

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## Пользовательские переменные

Кроме специальных переменных ${sources}, ${services} и ${title}, в шаблоне страницы могут присутствовать произвольные пользовательские переменные. Такие переменные должны быть объявлены в параметре `custom` конфигурации страницы. Этот параметр представляет собой простой словарь из строки в строку. В ключах прописаны названия пользовательских переменных, а в значениях - соответствующие значения пользовательских переменных, которые нужно подставить в шаблон страницы. Пример:

**Фрагмент шаблона**

    <div class="link-box">
        <a href="${href}>${text}</a>
    </div>

**Конфигурация страницы**

    {
        ...
        
        "custom": {
            "href" : "http://google.com",
            "text" : "Google!"
        },
        
        ...
    }

**В результате компиляции получится следующий фрагмент HTML-страницы**

    <div class="link-box">
        <a href="http://google.com">Google!</a>
    </div>

### Подробнее

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

# Описание стандартных шаблонов

## base

Основной шаблон, подходящий для большинства страниц, разработанных по архитектуре JS + AJAX. Формат документа - HTML5. Перечислены основные метатеги, задан заголовок страницы и встроены скрипты. `<body>` содержит только внешние сервисы, а по сути - пуст. Никакие пользовательские переменные не требуются.

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <meta http-equiv="X-UA-Compatible" content="IE=9" />
            <title>${title}</title>
    ${sources}
        </head>
        <body>
    ${services}
        </body>
    </html>

## redirect

Шаблон для страницы автоматического перенаправления на заданный URL. Для работы требуется только одна пользовательская переменная `redirect`. Поскольку шаблон опирается на JavaScript, для оптимизации сайта вместо этого более предпочтительно пользоваться перенаправлениями Apache.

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

Выходной HTML-файл будет содержать только фрагмент HTML-кода для подключения CSS и JS-файлов данной страницы. Этот шаблон очень удобно использовать в том случае, если вы отказываетесь от первичного загрузчика jWidget SDK в пользу серверных динамических шаблонных генераторов HTML. Так выглядит этот шаблон:

    ${sources}

### Подробнее

* [Первичный загрузчик](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9F%D0%B5%D1%80%D0%B2%D0%B8%D1%87%D0%BD%D1%8B%D0%B9-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D1%87%D0%B8%D0%BA)
* [Совмещение jWidget SDK с PHP и пр. серверными генераторами HTML](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A1%D0%BE%D0%B2%D0%BC%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-jWidget-SDK-%D1%81-PHP-%D0%B8-%D0%BF%D1%80.-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BD%D1%8B%D0%BC%D0%B8-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0%D0%BC%D0%B8-HTML)

## services

Выходной HTML-файл будет содержать только фрагмент HTML-кода для подключения внешних сервисов данной страницы. Как и `sources`, этот шаблон очень удобно использовать в том случае, если вы отказываетесь от первичного загрузчика jWidget SDK в пользу серверных динамических шаблонных генераторов HTML. Так выглядит этот шаблон:

    ${services}

### Подробнее

* [Первичный загрузчик](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9F%D0%B5%D1%80%D0%B2%D0%B8%D1%87%D0%BD%D1%8B%D0%B9-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D1%87%D0%B8%D0%BA)
* [Совмещение jWidget SDK с PHP и пр. серверными генераторами HTML](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A1%D0%BE%D0%B2%D0%BC%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-jWidget-SDK-%D1%81-PHP-%D0%B8-%D0%BF%D1%80.-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BD%D1%8B%D0%BC%D0%B8-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0%D0%BC%D0%B8-HTML)

# Заключение

HTML-шаблоны jWidget SDK очень просты и не поддерживают продвинутых возможностей современных HTML-шаблонных движков, потому что сложная серверная генерация HTML не является задачей jWidget SDK. В современном веб-программировании все большую популярность приобретает архитектура JS + AJAX + WebService, которая предполагает полную динамическую генерацию HTML-содержимого страницы на стороне клиента. Именно на такие приложения ориентируется jWidget SDK. В большинстве случаев, шаблона `base` вполне достаточно: раздел `<head>` включает основные заголовки страницы, а `<body>` либо пуст, либо содержит простые скрипты внешних сервисов.

Если вас не устраивает механизм шаблонов jWidget SDK, но вам по вкусу сторона системы, отвечающая за оптимизацию JS-кода, то обратитесь к разделу [Совмещение jWidget SDK с PHP и пр. серверными генераторами HTML](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A1%D0%BE%D0%B2%D0%BC%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-jWidget-SDK-%D1%81-PHP-%D0%B8-%D0%BF%D1%80.-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BD%D1%8B%D0%BC%D0%B8-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0%D0%BC%D0%B8-HTML).
