[<< JavaScript API 0.5](Документация-jWidget-SDK-0.5.-JavaScript-API)

**Функция** `JWSDK.getTimestamp`(`resourceName`:`String`):`Integer`

Возвращает дату модификации ресурса в формате Unix Timestamp.

Ресурс должен быть зарегистрирован в конфигурации текущего пакета. Ресурс регистрируется путем его включения в список `timestamps` конфигурации пакета:

    {
        ...
        "timestamps" : [
            "application/videoPlayer.swf"
        ]
        ...
    }

Функция используется для предотвращения взятия ресурса из браузерного кэша, даже если он изменился на сервере.

**Пример**

    var resourceName = "application/videoPlayer.swf";
    var url = "/" + resourceName + "?_dc=" + JWSDK.getTimestamp(resourceName);

## Аргументы

### resourceName

`resourceName`:`String`

Обязательный аргумент. Название ресурса (путь относительно папки веб-контента).

## Результат

`return`:`Integer`

Дата модификации ресурса в формате Unix Timestamp.
