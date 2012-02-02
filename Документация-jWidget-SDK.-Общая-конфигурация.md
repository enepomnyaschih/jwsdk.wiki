[<< На главную](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-jWidget-SDK%3F)

[<< Документация jWidget SDK](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK)

Общая конфигурация jWidget SDK задается в файле `jwidget/build/config.json`. В репозитории `jwsdk` вместо этого файла можно найти файл `jwidget/build/config.json.template`. Это сделано во избежание конфликтов вашего репозитория с репозиторием `jwsdk`, поскольку файл общей конфигурации поддается изменению. Для того, чтобы корректно установить jWidget SDK, необходимо скопировать файл `config.json.template` в `config.json`, и произвести в нем настройку.

Вид файла общей конфигурации по умолчанию:

    {
        "configPath"    : "config",
        "jslistsPath"   : "config/jslists",
        "modesPath"     : "config/modes",
        "servicesPath"  : "config/services",
        "templatesPath" : "config/templates",
        
        "pagesFolder"   : "pages",
        
        "publicPath"    : "../public",
        "buildUrl"      : "build",
        "pagesUrl"      : "pages",
        
        "tempPath"      : "temp",
        
        "urlPrefix"     : "/"
    }

При решении большинства задач файл общей конфигурации менять не приходится. Все параметры являются обязательными. Других параметров нет.

# Описание параметров общей конфигурации

## configPath

    "configPath" : "config"

Обязательный строковый параметр. Задает путь к папке конфигурации относительно текущей директории (`jwidget/build`). Является базовым местом поиска конфигурации страниц, а именно:

* Параметр общей конфигурации `pagesFolder` задается относительно `configPath`
* Параметр страницы `base` задается относительно `configPath`

### Подробнее

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## jslistsPath

    "jslistsPath" : "config/jslists"

Обязательный строковый параметр. Задает путь к папке конфигурации JS-списков относительно текущей директории (`jwidget/build`). При чтении JS-списков данная папка поддается рекурсивному обходу.

### Подробнее

* [Конфигурация JS-списков](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-JS-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%B2)

## modesPath

    "modesPath" : "config/modes"

Обязательный строковый параметр. Задает путь к папке конфигурации режимов компиляции относительно текущей директории (`jwidget/build`).

### Подробнее

* [Режимы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

## servicesPath

    "servicesPath" : "config/services"

Обязательный строковый параметр. Задает путь к папке конфигурации внешних сервисов относительно текущей директории (`jwidget/build`).

### Подробнее

* [Конфигурация внешних сервисов](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B2%D0%BD%D0%B5%D1%88%D0%BD%D0%B8%D1%85-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2)

## templatesPath

    "templatesPath" : "config/templates"

Обязательный строковый параметр. Задает путь к папке шаблонов страниц относительно текущей директории (`jwidget/build`).

### Подробнее

* [Шаблоны страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## pagesFolder

    "pagesFolder" : "pages"

Обязательный строковый параметр. Задает путь к папке конфигурации страниц относительно директории, указанной в параметре общей конфигурации `configPath`. При чтении конфигурации страниц данная папка поддается рекурсивному обходу.

### Подробнее

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

## publicPath

    "publicPath" : "../public"

Обязательный строковый параметр. Задает путь к папке веб-контента относительно текущей директории (`jwidget/build`). Играет следующую роль:

* Пути к исходным CSS и JS-файлам в JS-списках и конфигурации страниц задаются относительно `publicPath`
* Параметры общей конфигурации `buildUrl` и `pagesUrl` задаются относительно `publicPath`

## buildUrl

    "buildUrl" : "build"

Обязательный строковый параметр. Задает путь к папке, содержащей выходные min.js-файлы релизной компиляции, относительно `publicPath`. Играет следующую роль:

* В ходе релизной компиляции здесь создаются min.js-файлы, соответствующие всем существующим JS-спискам
* После релизной компиляции в выходных html-файлах все URL'ы корректно ссылаются на min.js-файлы с учетом значения `buildUrl`

### Подробнее

* [Конфигурация JS-списков](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-JS-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%BE%D0%B2)
* [Выходные файлы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%92%D1%8B%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

## pagesUrl

    "pagesUrl" : "pages"

Обязательный строковый параметр. Задает путь к папке, содержащей выходные html-файлы, относительно `publicPath`. Играет следующую роль:

* В ходе компиляции здесь создаются html-файлы, соответствующие всем существующим конфигурациям страниц
* При обращении к URL `/<путь_без_расширения>` благодаря первичному загрузчику происходит Apache-перенаправление на страницу `/pages/<путь>.html`
* При обращении к URL `/` благодаря первичному загрузчику происходит Apache-перенаправление на страницу `/pages/index.html`

### Подробнее

* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)
* [Первичный загрузчик](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9F%D0%B5%D1%80%D0%B2%D0%B8%D1%87%D0%BD%D1%8B%D0%B9-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D1%87%D0%B8%D0%BA)
* [Выходные файлы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%92%D1%8B%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

## tempPath

    "tempPath" : "temp"

Обязательный строковый параметр. Задает путь к временной папке, создаваемой в ходе компиляции, относительно текущей директории (`jwidget/build`). Папка предназначена для сохранения объединенных, но еще не сжатых JS-файлов, соответствующих JS-спискам.

### Подробнее

* [Выходные файлы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%92%D1%8B%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)

## urlPrefix

    "urlPrefix" : "/"

Обязательный строковый параметр. Задает базовый URL для содержимого папки с веб-контентом (`publicPath`). Используется в тех редких ситуациях, когда приложение обладает очень сложной логикой Apache-редиректов, и весь веб-контент удобно разместить по иному базовому URL.

Пусть в некотором проекте одновременно используется WordPress, Java Spring и jWidget. WordPress служит для реализации маркетинговой части, а Java и jWidget - прикладной части. Поскольку WordPress серьезно усложняет логику Apache-редиректов, то удобно разместить весь веб-контент прикладной части по одному базовому URL, а Java - по второму. Например, при обращении по базовому URL `/jwidget/` запрос идет к веб-контенту, при обращении по базовому URL `/api/` запрос идет к Java, а все остальные запросы успешно отдаются WordPress. Для реализации такой функциональности требуются хорошие навыки конфигурации Apache.

### Пример

Пусть `"urlPrefix" : "/jwidget/"`, а конфигурация страницы содержит следующий список исходных файлов:

    "css" : [
        "thirdparty/jquery-ui.css"
    ],
    
    "js" : [
        "thirdparty/jquery-ui.js",
        "myapp/app.js"
    ]

Пути к файлам прописаны относительно директории веб-контента (`publicPath`). Тогда в результате компиляции выходной HTML-файл будет содержать следующий фрагмент:

    <link rel="stylesheet" type="text/css" href="/jwidget/thirdparty/jquery-ui.css" />
    <script type="text/javascript" charset="utf-8" src="/jwidget/thirdparty/jquery-ui.js"></script>
    <script type="text/javascript" charset="utf-8" src="/jwidget/myapp/app.js"></script>

### Подробнее

* [Первичный загрузчик](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9F%D0%B5%D1%80%D0%B2%D0%B8%D1%87%D0%BD%D1%8B%D0%B9-%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D1%87%D0%B8%D0%BA)
