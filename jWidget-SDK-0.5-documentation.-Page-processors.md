[<< jWidget SDK 0.5 documentation](jWidget-SDK-0.5-documentation)

jWidget SDK provides the next page processors:

* Page HTML file processor
* HTML snippets processor for JS and CSS attachment
* JSON file processor with lists of JS and CSS files

Each processor generates its own output for each file of [page configuration](jWidget-SDK-0.5-documentation.-Pages-config).

## Page HTML file processor

Perfect solution for a project based on plain HTML files.

Follow next steps to configure HTML files output for your pages:

1. Define next parameters in [global configuration file](jWidget-SDK-0.5-documentation.-Global-config):

* `templatesPath` - path to a folder with HTML templates relative to `jwsdk-config`
* `pagesUrl` - path to a folder with output files relative to `publicPath`

2. Create several [page templates](jWidget-SDK-0.5-documentation.-Page-templates) in folder `templatePath`.

3. In each [page configuration file](jWidget-SDK-0.5-documentation.-Pages-config), specify template name in `template` parameter.

After project build, you'll get HTML files for all your pages. Output files will be generated in folder `pagesUrl`.

You can find a project template with such configuration in folder `templates/empty_project_html`. You can find a sample project with such configuration in folder `templates/sample_project_html`. Both projects contain a special file `public/.htaccess` which provides simple routing for your Web server.

## HTML snippets processor for JS and CSS attachment

A simplified version of previous processor. Generates HTML snippets for JS and CSS attachment instead of fully-functional Web pages. This is a good choice for integration with PHP or another server-side HTML generator.

To configure this, you need to specify parameter `snippetsPath` in [global configuration file](jWidget-SDK-0.5-documentation.-Global-config) - path to a folder with output files relative to `jwsdk-config`.

In result of project build, you'll get 2 output files per page: `<page_name>.js.html` and `<page_name>.css.html`. Now it is enough to include the contents of these files in your PHP script at the appropiate position.

You can find a project template with such configuration in folder `templates/empty_project_php`. You can find a sample project with such configuration in folder `templates/sample_project_php`. You can find a simple API for your application integration with jWidget SDK in a file `public/include/jwsdk.php`. In PHP action, call function `jwsdk_page` first to specify the name of current page, and call functions `jwsdk_js` and `jwsdk_css` after that to get the HTML snippets for JS and CSS attachments.

## JSON file processor with lists of JS and CSS files

The lowest-leve processor. Use it if neither else processor helps you. For example, you can use it to integrate with some CMS which dictates its own JS and CSS inclusion standard.

To configure this processor, please specify parameter `jsonPath` in [global configuration file](jWidget-SDK-0.5-documentation.-Global-config) - the path to a folder with output files relative to `jwsdk-config`.

In result of project build, you'll get output JSON files for all your pages. Output files will be generated in folder `jsonPath`: `<page_name>.json`. Output file is a JSON object which contains 2 arrays of URL: `js` and `css`.
