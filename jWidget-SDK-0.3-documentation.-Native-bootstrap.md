[<< jWidget SDK 0.3 documentation](jWidget-SDK-0.3-documentation)

jWidget SDK provides simple but convenient bootstrap for applications developed by JS + AJAX + WebService architecture. The bootstrap is a small `jwidget/public/.htaccess` Apache configuration file. It mades all jWidget SDK generated pages available by URL `http://localhost/<path_without_extension>`. Such URL will be treated as a web page by bootstrap, that's why all web content files (scripts, stylesheets, images) must have an extension.

Here is `.htaccess` file:

    RewriteEngine On

    RewriteRule ^$ /index
    RewriteRule ^([^\.]*[^/])/?$ /pages/$1.html

Here are two rules. First one translates `index` page to site homepage. Second one redirects all requests `/<path_without_extension>` to `/pages/<path>.html` providing access to corresponding site pages.

If this bootstrap is not sufficient for your project but you like other system capabilities, then setup jWidget SDK without native bootstrap by [this instruction](jWidget-SDK-setup-without-native-bootstrap).

### More

* [Pages config](jWidget-SDK-0.3-documentation.-Pages-config)

# Connection to web service

If your JS calls web service requests then you'll probably face the issue that all requests without URL are treated as requests to static HTML-pages in `jwidget/public/pages` folder. There are two ways to fix this issue:

* Use web service files without extension. For instance, simple PHP will be available. But Zend Framework or Java Restlet won't be available here, because requests without extension will lead to `jwidget/public/pages` folder because of `.htaccess` file logic
* Modify `.htaccess` file to specify a base URL (for instance, `/api`) which will trigger redirection to a web service. You will need advanced Apache configuration skills to configure such behavior
