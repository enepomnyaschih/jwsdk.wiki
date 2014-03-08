[<< jWidget SDK 0.5 documentation](jWidget-SDK-0.5-documentation)

Global jWidget SDK config is defined in `jwsdk-config/config.json` file.

## packagesPath

Required string parameter. Defines path to a folder of [package configs](jWidget-SDK-0.5-documentation.-Packages-config) relative to directory `jwsdk-config`.

## pagesPath

Required string parameter. Defines path to a folder of [page configs](jWidget-SDK-0.5-documentation.-Pages-config) relative to directory `jwsdk-config`. The pages are built recursively.

## templatesPath

Optional string parameter. Defines path to a folder of [page templates](jWidget-SDK-0.5-documentation.-Page-templates) for [HTML page processor](jWidget-SDK-0.5-documentation.-Page-processors). Path is defined relative to directory `jwsdk-config`.

## publicPath

Required string parameter. Defines path to DocumentRoot relative to current directory (`jwsdk-config`).

## buildUrl

Required string parameter. Defines path to a folder containing JS and CSS files, which are generated automatically by jWidget SDK in process of build, relative to `publicPath`.

## pagesUrl

Optional string parameter. Defines path to a folder where [HTML page processor](jWidget-SDK-0.5-documentation.-Page-processors) generates its output HTML files. Path is defined relative to `publicPath`.

## jsonPath

Optional string parameter. Defines path to a folder where [JSON file processor](jWidget-SDK-0.5-documentation.-Page-processors) generates its output JSON files. Path is defined relative to `jwsdk-config`.

## snippetsPath

Optional string parameter. Defines path to a folder where [HTML snippets processor](jWidget-SDK-0.5-documentation.-Page-processors) generates its output HTML files. Path is defined relative to `jwsdk-config`.

## tempPath

Required string parameter. Defines path to a folder containing temporary build files relative to directory `jwsdk-config`. Look there after release build - you can find something useful.

## urlPrefix

Required string parameter. Defines base URL for Web server static content. Should be used in rare cases when application has unusual routing logic.

## dynamicLoader

Required boolean parameter. Enables feature of [dynamic scripts loading](jWidget-SDK-0.5-documentation.-Dynamic-scripts-loading). If parameter `dynamicLoader` is set to `true`, then jWidget SDK will create header JS-files for all packages automatically, and those files will contain information for dynamic loading. Also, special lidrary jwsdk.js from document root will be attached to all pages automatically. Total size of the packages and the pages will be bigger.

## conversionLog

Required boolean parameter. Enables detailed log for all [resource conversions](jWidget-SDK-0.5-documentation.-Resources-attachment).

## embedDataUri

Required boolean parameter. Enables convertion of smaller images and fonts in CSS files to base64-encoded Data URI (weak Web optimization). Works for release build only.

## dataUriMaxSize

Required integer parameter. Defines maximum image and font size in bytes, if you want this file to be converted to base64-encoded Data URI in CSS file. Works only for `true` value of `embedDataUri` parameter.

## mimeTypes

Defines mime-types for image and font conversion to base64-encoded Data URI. By default, file has mime-type of `image/<extension>`.
