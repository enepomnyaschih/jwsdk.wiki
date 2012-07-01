[<< Документация jWidget SDK 0.3](Документация-jWidget-SDK-0.3)

jWidget SDK поддерживает замечательную возможность вынесения ресурсов (текст, JSON, HTML-шаблоны) в отдельные файлы.

### Постановка задачи

Поясню суть проблемы. Допустим, вы разрабатываете JS-компонент, который рендерится по HTML-шаблону с помощью jQuery:

**component.js**

    MyApp.Component = function(renderTo)
    {
        var el = jQuery(MyApp.Component.template);
        
        el.find(".myapp-component-hello").click(function(event) {
            event.preventDefault();
            alert("Hello world!");
        });
        
        jQuery(renderTo).append(el);
    }
    
    MyApp.Component.template =
        '<div class="myapp-component">' +
            '<a href="#" class="myapp-component-hello">Click me!</a>' +
        '</div>';

**application.js**

    function main()
    {
        MyApp.Component("body");
    }
    
    jQuery(main);

Обратите внимание: переменная `MyApp.Component.template` - это всего-лишь строка, в которой записана HTML-разметка. Чтобы соблюсти синтаксис JavaScript, мы вынуждены разбить строку на несколько частей, окружить каждую из них одинарными кавычками и соединить плюсами (конкатенациями). Это очень неудобно, особенно если шаблон гигантский. Есть большой соблазн вынести HTML-шаблон в отдельный HTML-файл, примерно так:

**component.html**

    <div class="myapp-component">
        <a href="#" class="myapp-component-hello">Click me!</a>
    </div>

Стало просто замечательно: представление компонента вынесено в отдельный HTML-файл, нам не нужно подгонять содержимое к синтаксису строк JavaScript, и текстовые редакторы будут подсвечивать HTML-синтаксис. Как теперь мы можем получить доступ к содержимому HTML-файла?

### Решение с помощью динамической загрузки ресурсов

Нам придется загружать этот HTML-файл с помощью AJAX. Но это неудобно, поскольку теперь мы не можем инициализировать приложение прямо из функции `main`: шаблон еще не загружен. Мы вынуждены дождаться загрузки HTML-шаблона, после чего инициализировать приложение:

**application.js**

    function main()
    {
        jQuery.ajax({
            url      : "component.html",
            type     : "get",
            dataType : "text",
            success  : function(response)
            {
                MyApp.Component.template = response;
                MyApp.Component("body");
            }
        });
    }
    
    jQuery(main);

Проблемы начинаются, когда этих шаблонов будет несколько. Вам придется делать множество вызовов jQuery.ajax, чтобы шаблоны загружались параллельно, и в обработчиках `success` проверять, есть ли еще что-то для загрузки. Более того, если один из запросов закончится неудачно, вам нужно будет как-то остановить загрузку оставшихся шаблонов и показать сообщение об ошибке.

Для решения этой проблемы можно воспользоваться существующими фреймворками для динамической загрузки JS и ресурсов, но, в любом случае, это отразится на производительности, и возникнут проблемы с браузерным кешированием. Вы можете узнать о недостатках динамической загрузки на странице [Сравнение архитектуры jWidget SDK с другими JavaScript архитектурами](Сравнение-архитектуры-jWidget-SDK-с-другими-JavaScript-архитектурами).

### Решение с помощью jWidget SDK

jWidget SDK предлагает иное решение поставленной задачи. Вместо динамической загрузки HTML-шаблона с помощью AJAX можно всего лишь сконфигурировать jWidget SDK так, чтобы во время компиляции приложения наш HTML-шаблон конвертировался в JS-файл, в котором объявляется нужная нам строковая переменная `MyApp.Component.template`.

Для этого необходимо указать файл ресурса в соответствующем пакете:

**jwidget/build/config/packages/application.json**

    {
        "resources" : [
            "component.js",
            "component.html : MyApp.Component.template",
            "application.js"
        ]
    }

Вот и все! Теперь при компиляции программы в отладочном режиме будет автоматически создан следующий файл:

**jwidget/public/build/resources/component.html.js**

    MyApp.Component.template = '<div class="myapp-component"><a href="#" class="myapp-component-hello">Click me!</a></div>';

Этот файл создан автоматически, он будет проигнорирован системой контроля версий Git (поскольку `jwidget/public/build` находится в `.gitignore`), он имеет JS-формат, и он будет автоматически подключен к вашей HTML-странице:

**jwidget/public/pages/application.html**

    ...
    <script type="text/javascript" charset="utf-8" src="/component.js?timestamp=123456789"></script>
    <script type="text/javascript" charset="utf-8" src="/build/resources/component.html.js?timestamp=123456789"></script>
    <script type="text/javascript" charset="utf-8" src="/application.js?timestamp=123456789"></script>
    ...

Более того, при компиляции в релизном режиме сгенерированный файл будет объединен с другими скриптами в соответствующем JS-списке и сжат в MIN.JS-файл:

**jwidget/public/pages/application.html (релизная версия)**

    ...
    <script type="text/javascript" charset="utf-8" src="/build/packages/application.min.js?timestamp=123456789"></script>
    ...

Теперь нам не нужен никакой AJAX-загрузчик, наш ресурсный HTML-файл загружается вместе со всеми скриптами статически.

### Преимущества выделения ресурсов в отдельные файлы

- Явное отделение логики программы от данных и представления
- Отсутствие необходимости оформлять ресурсы в виде JS-строк с кавычками и конкатенациями
- Подсветка синтаксиса в текстовых редакторах
- Возможность использования тех же файлов ресурсов иными частями приложения, то есть Flash-приложениями, бекендом
- Легкость нарезки HTML-файла, подготовленного специалистом-верстальщиком, в набор JS-компонентов

### Инструкция по подключению ресурсов

Все ресурсы указываются в списке `resources` файла [конфигурации пакетов](Документация-jWidget-SDK-0.3.-Конфигурация-пакетов).

Если тип ресурса соответствует расширению файла, то можно его подключить одной строкой:

    "resources" : [
        ...
        "<путь_к_файлу_ресурса> : <параметр1>, <параметр2>, ...",
        ...
    ]

Параметры подключения указываются через запятую, и отделены от пути к файлу ресурса двоеточием.

Если тип ресурса не соответствует расширению файла, то можно его подключить через JSON:

    "resources" : [
        ...
        {
            "path"        : "<путь_к_файлу_ресурса>",
            "type"        : "<тип_ресурса>",
            "param_name1" : "<параметр1>",
            "param_name2" : "<параметр2>"
        },
        ...
    ]

Параметры подключения зависят от типа ресурса. Как правило, одним из параметров передается имя переменной для сохранения ресурса. Если переменная не содержит точек, то она будет создана с ключевым словом `var`:

    var myResource = ...

Если имя переменной содержит точки, то предполагается, что соответствующее пространство имен заранее объявлено (ресурс не проверяет наличие пространства имен):

    MyApp.myResource = ...

## Типы ресурсов

### txt

Текстовый ресурс.

**Подключение строкой**

    "<путь>.txt : <имя_переменной>"

**Подключение через JSON**

    {
        "path" : "<путь>",
        "type" : "txt",
        "var"  : "<имя_переменной>"
    }

**Исходный файл resource.txt**

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
    tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
    veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
    commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
    velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat
    cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id
    est laborum.

**Результат компиляции build/resources/resource.txt.js**

    <имя_переменной> = 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod\n\
    tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim\n\
    veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea\n\
    commodo consequat. Duis aute irure dolor in reprehenderit in voluptate\n\
    velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat\n\
    cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id\n\
    est laborum.';

### json

JSON-ресурс.

**Подключение строкой**

    "<путь>.json : <имя_переменной>"

**Подключение через JSON**

    {
        "path" : "<путь>",
        "type" : "json",
        "var"  : "<имя_переменной>"
    }

**Исходный файл resource.json**

    {
        "name" : "Vasya Pupkin",
        "age"  : 28
    }

**Результат компиляции build/resources/resource.json.js**

    <имя_переменной> = {"name":"Vasya Pupkin","age":28};

### html

HTML-ресурс.

**Подключение строкой**

    "<путь>.html : <имя_переменной>"

**Подключение через JSON**

    {
        "path" : "<путь>",
        "type" : "html",
        "var"  : "<имя_переменной>"
    }

**Исходный файл resource.html**

    <div class="myapp-component">
        <a href="#" class="myapp-component-hello">Click me!</a>
    </div>

**Результат компиляции build/resources/resource.html.js**

    <имя_переменной> = '<div class="myapp-component"><a href="#" class="myapp-component-hello">Click me!</a></div>';

В отличие от текстового (txt) ресурса, html поддается оптимизации: удаляются лишние пробельные символы и переносы строк.

### jw.html

**Подключение строкой**

    "<путь>.jw.html : <имя_компонента>[, <имя_шаблона>]"

**Подключение через JSON**

    {
        "path"     : "<путь>",
        "type"     : "jw.html",
        "class"    : "<имя_компонента>",
        "template" : "<имя_шаблона>"
    }

HTML-шаблон компонента [`JW.UI.Component`](https://github.com/enepomnyaschih/jwui/blob/master/jwidget/public/ui/component.js), совместимый с фреймворком [jWidget UI](https://github.com/enepomnyaschih/jwui).

Имя шаблона по умолчанию равно `main` (основной шаблон `JW.UI.Component`).

**Исходный файл resource.jw.html**

    <div class="myapp-component">
        <a href="#" class="myapp-component-hello">Click me!</a>
    </div>

**Результат компиляции build/resources/resource.jw.html.js**

    JW.UI.template(<имя_компонента>, { <имя_шаблона>: '<div class="myapp-component"><a href="#" class="myapp-component-hello">Click me!</a></div>' });

### Подробнее

* [Конфигурация пакетов](Документация-jWidget-SDK-0.3.-Конфигурация-пакетов)
* [Выходные файлы компиляции](Документация-jWidget-SDK-0.3.-Выходные-файлы-компиляции)
