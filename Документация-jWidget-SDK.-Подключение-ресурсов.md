[<< Документация jWidget SDK](Документация-jWidget-SDK)

jWidget SDK поддерживает замечательную возможность вынесения ресурсов (текст, JSON, HTML-шаблоны) в отдельные файлы.

### Постановка задачи

Поясню суть проблемы. Допустим, вы разрабатываете JS-компонент, который рендерится по HTML-шаблону с помощью jQuery:

**component.js**

    MyApp.Component = function(renderTo)
    {
        renderTo = jQuery(renderTo);
        
        var el = jQuery(MyApp.Component.template);
        
        el.find(".myapp-component-hello").click(function(event) {
            event.preventDefault();
            alert("Hello world!");
        });
        
        renderTo.append(el);
        
        return {
            show: function()
            {
                this.el.show();
            },
            
            hide: function()
            {
                this.el.hide();
            }
        };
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

Обратите внимание: переменная `MyApp.Component.template` - это всего-лишь строка, в которой записана HTML-разметка. Чтобы соблюсти синтаксис JavaScript, мы вынуждены разбить строку на несколько частей, обрамить каждую из них одинарными кавычками и соединить плюсами (конкатенациями). Это очень неудобно, особенно если шаблон гигантский. Да и поскольку это всего-лишь строка JavaScript, в текстовом редакторе вы не увидите подсветки синтаксиса HTML. В общем, есть большой соблазн вынести HTML-шаблон в отдельный HTML-файл, примерно так:

**component.js**

    MyApp.Component = function(renderTo)
    {
        renderTo = jQuery(renderTo);
        
        var el = jQuery(MyApp.Component.template);
        
        el.find(".myapp-component-hello").click(function(event) {
            event.preventDefault();
            alert("Hello world!");
        });
        
        renderTo.append(el);
        
        return {
            show: function()
            {
                this.el.show();
            },
            
            hide: function()
            {
                this.el.hide();
            }
        };
    }

**component.html**

    <div class="myapp-component">
        <a href="#" class="myapp-component-hello">Click me!</a>
    </div>

Как теперь мы можем получить доступ к содержимому HTML-файла?

### Решение с помощью динамической загрузки ресурсов

Стало просто замечательно: представление компонента вынесено в отдельный HTML-файл, нам не нужно подгонять содержимое к синтаксису строк JavaScript, и текстовые редакторы будут подсвечивать HTML-синтаксис. Далее, нам придется загружать этот HTML-файл с помощью AJAX. Но это тоже очень неудобно, поскольку теперь мы не можем инициализировать приложение прямо из функции `main`: шаблон еще не загружен. Мы вынуждены дождаться загрузки HTML-шаблона, после чего инициализировать приложение:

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

Но это еще цветочки, а ягодки начинаются, когда этих шаблонов будет несколько. Вам придется делать множество вызовов jQuery.ajax, чтобы шаблоны загружались параллельно, и в обработчиках `success` проверять, есть ли еще что-то для загрузки. Более того, если один из запросов закончится неудачно, вам нужно будет как-то остановить загрузку оставшихся шаблонов и показать сообщение об ошибке.

Для решения этой проблемы можно воспользоваться существующими фреймворками для динамической загрузки JS и ресурсов, но, в любом случае, это отразится на производительности, и возникнут проблемы с браузерным кешированием. Вы можете узнать о недостатках динамической загрузки на странице [Сравнение архитектуры jWidget SDK с другими JavaScript архитектурами](Сравнение-архитектуры-jWidget-SDK-с-другими-JavaScript-архитектурами).

### Решение с помощью jWidget SDK

jWidget SDK предлагает иное решение поставленной задачи. Вместо динамической загрузки HTML-шаблона с помощью AJAX можно всего лишь сконфигурировать jWidget SDK так, чтобы во время компиляции приложения наш HTML-шаблон конвертировался в JS-файл, в котором объявляется нужная нам строковая переменная `MyApp.Component.template`.

Для этого необходимо указать файл ресурса в соответствующем JS-списке:

**jwidget/build/config/jslists/application.jslist**

    component.js
    component.html : MyApp.Component.template
    application.js

Вот и все! Теперь при компиляции программы в отладочном режиме будет автоматически создан следующий файл:

**jwidget/public/build/component.html.js**

    MyApp.Component.template = '<div class="myapp-component"><a href="#" class="myapp-component-hello">Click me!</a></div>';

Этот файл создан автоматически, он будет проигнорирован системой контроля версий Git (поскольку `jwidget/public/build` находится в `.gitignore`), он имеет JS-формат, и он будет автоматически подключен к вашей HTML-странице:

**jwidget/public/pages/application.html**

    ...
    <script type="text/javascript" charset="utf-8" src="/component.js?timestamp=123456789"></script>
    <script type="text/javascript" charset="utf-8" src="/build/component.html.js?timestamp=123456789"></script>
    <script type="text/javascript" charset="utf-8" src="/application.js?timestamp=123456789"></script>
    ...

Более того, при компиляции в релизном режиме сгенерированный файл будет объединен с другими скриптами в соответствующем JS-списке и сжат в MIN.JS-файл.

Теперь нам не нужен никакой AJAX-загрузчик, наш ресурсный HTML-файл загружается вместе со всеми скриптами, и мы счастливы вернуть `application.js` в первоначальный вид:

**application.js**

    function main()
    {
        MyApp.Component("body");
    }
    
    jQuery(main);

### Преимущества выделения ресурсов в отдельные файлы

- Явное отделение логики программы от данных и представления
- Отсутствие необходимости оформлять ресурсы в виде JS-строк с кавычками и конкатенациями
- Подсветка синтаксиса в текстовых редакторах
- Возможность использования тех же файлов ресурсов иными частями приложения, то есть Flash-приложениями, бекендом
- Легкость нарезки HTML-файла, подготовленного специалистом-верстальщиком, в набор JS-компонентов

### Инструкция по подключению ресурсов

Все ресурсы подключаются только в [конфигурации JS-списков](Документация-jWidget-SDK.-Конфигурация-JS-списков). Прямое подключение через [конфигурации страниц](Документация-jWidget-SDK.-Конфигурация-страниц) ожидается в новых версиях jWidget SDK. Ресурс подключается следующим образом:

    <путь_к_файлу_ресурса> : <параметр1>, <параметр2>, ...

Тип ресурса автоматически распознается по расширению файла. Параметры подключения указываются через запятую, и отделены от пути к файлу ресурса двоеточием.

Параметры подключения зависят от типа ресурса. Как правило, первым параметром передается имя переменной для сохранения ресурса. Если переменная не содержит точек, то она будет создана с ключевым словом `var`:

    var myResource = ...

Если имя переменной содержит точки, то предполагается, что соответствующее пространство имен заранее объявлено (ресурс не проверяет наличие пространства имен):

    MyApp.myResource = ...

## Типы ресурсов

### txt

    *.txt : <имя_переменной>

Текстовый ресурс.

**Исходный файл resource.txt**

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
    tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim
    veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea
    commodo consequat. Duis aute irure dolor in reprehenderit in voluptate
    velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat
    cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id
    est laborum.

**Результат компиляции `build/resource.txt.js`**

    <имя_переменной> = 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod\n\
    tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim\n\
    veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea\n\
    commodo consequat. Duis aute irure dolor in reprehenderit in voluptate\n\
    velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat\n\
    cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id\n\
    est laborum.';

### json

    *.json : <имя_переменной>

JSON-ресурс.

**Исходный файл resource.json**

    {
        "name" : "Vasya Pupkin",
        "age"  : 28
    }

**Результат компиляции `build/resource.json.js`**

    <имя_переменной> = {
        "name" : "Vasya Pupkin",
        "age"  : 28
    };

### html

    *.html : <имя_переменной>

HTML-ресурс.

**Исходный файл resource.html**

    <div class="myapp-component">
        <a href="#" class="myapp-component-hello">Click me!</a>
    </div>

**Результат компиляции `build/resource.html.js`**

    <имя_переменной> = '<div class="myapp-component"><a href="#" class="myapp-component-hello">Click me!</a></div>';

### jw.html

    *.jw.html : <имя_компонента>, [ <имя_шаблона> ]

HTML-шаблон компонента [`JW.UI.Component`](https://github.com/enepomnyaschih/jwui/blob/master/jwidget/public/ui/component.js), совместимый с фреймворком [jWidget UI](https://github.com/enepomnyaschih/jwui).

Имя шаблона по умолчанию равно [`main`] (основной шаблон `JW.UI.Component`).

**Исходный файл resource.jw.html**

    <div class="myapp-component">
        <a href="#" class="myapp-component-hello">Click me!</a>
    </div>

**Результат компиляции `build/resource.jw.html.js`**

    JW.UI.template(<имя_компонента>, { <имя_шаблона>: '<div class="myapp-component"><a href="#" class="myapp-component-hello">Click me!</a></div>' });

### Подробнее

* [Конфигурация JS-списков](Документация-jWidget-SDK.-Конфигурация-JS-списков)
* [Выходные файлы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%92%D1%8B%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)
