[<< jWidget SDK 0.4 documentation](jWidget-SDK-0.4-documentation)

The main goal of building a project based on jWidget SDK is a creation of HTML-files for your application pages, or HTML-fragments for JS and CSS files attachment. You must select a template for every application page. Templates are located in a folder `jwsdk-config/templates`. Standard jWidget SDK download contains next templates:

* `base` - HTML5 page template, compatible with [native bootstrap](jWidget-SDK-0.4-documentation.-Native-bootstrap)
* `redirect` - template for redirection to specific URL
* `sources` - template of HTML-fragment for page JS and CSS-files attachment, compatible with [arbitrary foreign bootstrap](jWidget-SDK-setup-without-bootstrap)

Template is attached to a page via `template` parameter of [page config](jWidget-SDK-0.4-documentation.-Pages-config):

    {
        "template" : "sample/base", // Select template jwsdk-config/templates/sample/base.html
        ...
    }

Developer can create own arbitrary templates. Here is an example of such template:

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
            
            <a href="https://github.com/enepomnyaschih/jwsdk/wiki/Sample-with-native-bootstrap">Sample explaination in details</a>
        </body>
    </html>

jWidget SDK HTML-template is a simple HTML-file containing special tags "${...}". There are multiple kinds of these tags:

* `${sources}` - insert `<link>` and `<script>` tags list to attach all CSS and JS files of this page
* `${js}` - insert only `<script>` tags list to attach all JS files of this page
* `${css}` - insert only `<link>` tags list to attach all CSS files of this page
* `${xxxx}` - insert a variable from [page config](jWidget-SDK-0.4-documentation.-Pages-config)
* `${+xxxx}` - insert another template
* `${?xxxx}` - selective insertion tag

# HTML-template tags

## ${sources}

This variable is expanded into list of `<link>` and `<script>` tags to attach all CSS and JS files defined in [page config](jWidget-SDK-0.4-documentation.-Pages-config). Considering build mode, different JS and CSS-files are attached to the page:

* In debug mode, all source JS and CSS-files of the page are attached
* In release mode, compressed MIN.JS/CSS-files of the page are attached

Source JS and CSS-files are listed in [config of packages](jWidget-SDK-0.4-documentation.-Package-config) attached to a page.

Parameter `timestamp` is appended to URLs of all files, and it is equal to the last modification date of corresponding file. This parameter prevents taking of old file version from browser cache.

Every script is attached in universal UTF-8 encoding.

Sample of an expanded fragment in result of debug build:

            <link rel="stylesheet" type="text/css" href="/sample/base.css?timestamp=1327224602" />
            <link rel="stylesheet" type="text/css" href="/sample/app.css?timestamp=1327224602" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/alert.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/console.js?timestamp=1327245392"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/output/document.js?timestamp=1327245421"></script>
            <script type="text/javascript" charset="utf-8" src="/sample/app.js?timestamp=1327224602"></script>

The next fragment can be generated in result of release build:

            <link rel="stylesheet" type="text/css" href="/build/packages/sample-base.min.css?timestamp=1327941419" />
            <link rel="stylesheet" type="text/css" href="/build/packages/sample-app.min.css?timestamp=1327941419" />
            <script type="text/javascript" charset="utf-8" src="/thirdparty/jquery-1.7.1.min.js?timestamp=1327224602"></script>
            <script type="text/javascript" charset="utf-8" src="/build/packages/sample-base.min.js?timestamp=1327941419"></script>
            <script type="text/javascript" charset="utf-8" src="/build/packages/sample-app.min.js?timestamp=1327941417"></script>

### More

* [Packages config](jWidget-SDK-0.4-documentation.-Packages-config)
* [Pages config](jWidget-SDK-0.4-documentation.-Pages-config)

## ${js}

This variable is expanded into list of `<script>` tags to attach all JS files defined in [page config](jWidget-SDK-0.4-documentation.-Pages-config). See `${sources}` for details.

## ${css}

This variable is expanded into list of `<link>` tags to attach all CSS files defined in [page config](jWidget-SDK-0.4-documentation.-Pages-config). See `${sources}` for details.

## Custom variables ${xxxx}

Besides special variable `${sources}`, page template can contain arbitrary custom variables. Such variables must be defined in page config. Example:

**Template fragment**

    <div class="link-box">
        <a href="${href}>${text}</a>
    </div>

**Page config**

    {
        ...
        "href" : "http://google.com",
        "text" : "Google!",
        ...
    }

**The next fragment of HTML-page will be generated in result of build**

    <div class="link-box">
        <a href="http://google.com">Google!</a>
    </div>

### More

* [Pages config](jWidget-SDK-0.4-documentation.-Pages-config)

## Template inclusion ${+xxxx}

Any tag `${+some-template}` in template will be expanded into contents of another template `some-template`. All tags inside template `some-template` will be correctly handled and expanded into corresponding HTML-fragments.

This feature can help to prevent HTML-template parts copying.

## Selective inclusion ${?xxxx}

If a fragment is wrapped into tags `${?debug} ... ${?end}`, it will be included into page output HTML file in debug mode only.

If a fragment is wrapped into tags `${?release} ... ${?end}`, it will be included into page output HTML file in release mode only.

This feature can help to add some meta information and attach external services to the page in a single project build mode only.

# Standard templates description

## base

Base template which fits for the majority of pages developed by JS + AJAX architecture. Document format is HTML5. Main meta tags are enumerated, page title is defined and scripts are inserted. Tag `<body>` is empty. Only one custom variable `title` required. The places for your meta information and external services are highlighted in the template, so they will exist only in release mode.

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

Template for automatic redirection to specified URL. Only one custom variable `redirect` required. Since template is based on JavaScript, we recommend to use native web server redirections for better performance instead of this template (for instance, Apache rewrite rules).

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

Output HTML-file will contain only HTML-fragment for attachment of JS and CSS files on this page. This template is useful if you refuse native jWidget SDK bootstrap in order to use server-side dynamic HTML generator like PHP or JSP. Template contents:

    ${sources}

### More

* [jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap)

# Conclusion

jWidget SDK HTML-templates are very simple and don't support any advanced features of modern HTML-templating engines, because complex server-side HTML generation is not a main goal of jWidget SDK. In modern web programming, architecture JS + AJAX + WebService is becoming more popular, and it suggests complete dynamic generation of page HTML content on client side. In most cases, `base` template is enough for this architecture: `<head>` section includes the most common page headers, and `<body>` is either empty or contains simple scripts of external services.
