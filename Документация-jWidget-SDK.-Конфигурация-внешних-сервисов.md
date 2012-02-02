[<< На главную](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-jWidget-SDK%3F)

[<< Документация jWidget SDK](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK)

jWidget SDK поддерживает возможность подключения внешних сервисов к страницам вашего приложения. Внешний сервис - это программа, которая добавляет определенную функциональность на вашу веб-страницу. Примеры внешних сервисов: Google Analytics, GetSatisfaction, IntercomApp. Как правило, при установке внешнего сервиса на ваш сайт предлагается небольшой фрагмент HTML-кода, который рекомендуется вставить в конец тега `<body>`.

HTML-код внешних сервисов размещается в HTML-файлах в папке `jwidget/build/config/services`. Стандартная поставка jWidget SDK не предоставляет ни одного файла внешнего сервиса, поэтому создавать их придется с нуля на основе примеров и документации. Например, для подключения сервиса Google Analytics следует создать файл `jwidget/build/config/services/googleAnalytics.html` со следующим содержимым:

    <script type="text/javascript">
        var _gaq = _gaq || [];
        _gaq.push(['_setAccount', 'UA-XXXXXXX-X']); // ID сайта
        _gaq.push(['_trackPageview']);
        (function() {
            var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
            ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
            var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
        })();
    </script>

Уникальность jWidget SDK в отношении внешних сервисов состоит в возможности гибкой конфигурации этих сервисов. Можно определить, в каких режимах компиляции и на каких страницах будет подключен той или иной внешний сервис. Делается это с помощью параметра `services` файлов конфигурации режимов компиляции и файлов конфигурации страниц. Этот параметр представляет собой словарь из строки в true/false. В качестве ключа указывается название внешнего сервиса, а в значении указывается true, если вы желаете включить этот внешний сервис, и false, если вы желаете его выключить (если он был включен в другом, ранее прочтенном, файле конфигурации). По умолчанию все внешние сервисы отключены. Пример включения сервиса Google Analytics:

    "services": {
        "googleAnalytics" : true
    }

Поскольку сервисы можно включать и выключать, поясню, в каком порядке считывается информация о конфигурации внешних сервисов:

1. В первую очередь, считывается общий файл конфигурации режимов компиляции: `jwidget/build/config/modes/common.json`. Здесь следует определять внешние сервисы, по умолчанию подключенные ко всем страницам приложения, независимо от режима компиляции
1. Далее, считывается конкретный файл конфигурации режима компиляции: `jwidget/build/config/modes/debug.json` или `jwidget/build/config/modes/release.json`, в зависимости от режима компиляции. Здесь следует определять внешние сервисы, по умолчанию подключенные ко всем страницам приложения в данном конкретном режиме компиляции
1. Далее, считывается конфигурация страницы, начиная с базовой конфигурации и заканчивая конкретной конфигурацией страницы. Здесь следует окончательно корректировать настройку внешних сервисов на странице

В результате чтения всех этих конфигураций и формируется список тех сервисов, которые нужно подключить к данной странице.

### Подробнее

* [Режимы компиляции](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC%D1%8B-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D0%B8)
* [Конфигурация страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)
* [Шаблоны страниц](https://github.com/enepomnyaschih/jwsdk/wiki/%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D1%8F-jWidget-SDK.-%D0%A8%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86)

# Примеры подключения внешних сервисов

## Google Analytics

Google Analytics (http://www.google.com/analytics/) следует подключать ко всем страницам сайта, но только в релизном режиме работы. Какой смысл собирать статистику посещений приложения во время его разработки в режиме отладки?

Начнем с создания файла `jwidget/build/config/services/googleAnalytics.html`:

    <script type="text/javascript">
        var _gaq = _gaq || [];
        _gaq.push(['_setAccount', 'UA-XXXXXXX-X']); // ID сайта
        _gaq.push(['_trackPageview']);
        (function() {
            var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
            ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
            var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
        })();
    </script>

Далее, включим этот сервис в релизном режиме компиляции. Для этого откроем файл `jwidget/build/config/modes/release.json` и пропишем там параметр для включения сервиса:

    {
        "services": {
            "googleAnalytics": true
        },
        
        "custom": {
        }
    }

## IntercomApp

Данный пример несколько сложен и может показаться хаком, но он действительно работает и показывает, как можно решить редкую нетривиальную задачу при разработке AJAX-приложения.

Уникальность IntercomApp (http://intercom.io/) как внешнего сервиса состоит в том, что для его подключения необходимо знать данные о текущем пользователе (имя, email и пр.). Примерно вот такую радость нужно вставить где-то в HTML-код приложения:

    <script>
        var intercomSettings = {
            app_id     : ${app_id},    // Идентификатор приложения
            email      : ${email},     // email текущего пользователя
            created_at : ${created_at} // Дата регистрации пользователя
        };
        (function() {
            function async_load() {
                var s = document.createElement('script');
                s.type = 'text/javascript';
                s.async = true;
                s.src = 'https://api.intercom.io/api/js/library.js';
                var x = document.getElementsByTagName('script')[0];
                x.parentNode.insertBefore(s, x);
            }
            
            if (window.attachEvent) {
                window.attachEvent('onload', async_load);
            } else {
                window.addEventListener('load', async_load, false);
            };
        })();
    </script>

Статическая HTML-страница не может содержать такой информации, как email пользователя и дата его регистрации. Поэтому начнем с того, что напишем скрипт, загружающий данные текущего пользователя через AJAX с веб-сервера и формирующий необходимый код для подключения IntercomApp. Поместим этот скрипт в `jwidget/public/boot.js`:

    var accountData;
    var intercomSettings;
    
    function onAccountLoad(response)
    {
        accountData = response;
        
        intercomSettings = {
            app_id     : 'my_hardcoded_id',
            email      : accountData.email,
            created_at : accountData.created_at
        };
        
        var s = document.createElement('script');
        s.type = 'text/javascript';
        s.async = true;
        s.src = 'https://api.intercom.io/api/js/library.js';
        var x = document.getElementsByTagName('script')[0];
        x.parentNode.insertBefore(s, x);
    }
    
    jQuery(function() {
        jQuery.ajax({
            url      : "/api/account",
            type     : "get",
            dataType : "json",
            success  : onAccountLoad
        });
    });

Ну вот, IntercomApp заработал. Теперь мне хотелось бы воспользоваться возможностями jWidget SDK для того, чтобы настроить подключение этого сервиса к разным страницам. Несмотря на то, что вышеприведенный код, загружающий данные пользователя, подключается к каждой странице, мне хотелось бы, чтобы IntercomApp работал только на основной странице приложения `http://localhost/application`, а на остальных страницах был отключен. Для этого определим этот внешний сервис в файле `jwidget/build/config/services/intercomApp.html`:

    <script type="text/javascript">
        window.intercomEnabled = true;
    </script>

Как видно, подключение этого сервиса всего-навсего провоцирует создание глобальной переменной `intercomEnabled`, установленной в true. Теперь немного изменим скрипт по загрузке данных пользователя, добавив страж перед инициализацией IntercomApp:

    ...
    
    function onAccountLoad(response)
    {
        accountData = response;
        
        if (!window.intercomEnabled)
            return;
        
        intercomSettings = {
        ...

И, наконец, подключим этот сервис к нужной странице. Для этого поменяем файл `jwidget/build/config/pages/application.json`:

    {
        ...
        
        "services": {
            "googleAnalytics" : true
        }
        
        ...
    }

Надеюсь, примеры окажутся вам полезными.
