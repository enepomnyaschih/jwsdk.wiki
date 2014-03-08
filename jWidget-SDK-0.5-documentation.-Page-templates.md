[<< jWidget SDK 0.5 documentation](jWidget-SDK-0.5-documentation)

You must create several page templates in order to configure [HTML page processor](jWidget-SDK-0.5-documentation.-Page-processors). Templates are located in folder `jwsdk-config/templates`. Template is attached to a page by spcifying `template` parameter in [page configuration file](jWidget-SDK-0.5-documentation.-Pages-config):

    {
        "template" : "sample/base",      // select template jwsdk-config/templates/sample/base.html
        "template" : "sample/base.phtml" // extension is allowed
        ...
    }

jWidget SDK HTML templates are very simple and they don't support advanced capabilities of modern template engines. Nevertheless, it is enough for the majority of AJAX applications. If this is not enough for you, please use PHP/ASP/JSP in combination with [HTML snippets processor](jWidget-SDK-0.5-documentation.-Page-processors).

Template sample:

    <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8" />
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <title>${title}</title>
    ${css}
        </head>
        <body>
            ${?debug}
            <h3>This is debug version!</h3>
            ${?end}
            
            ${?release}
            <h3>This is release version!</h3>
            ${?end}
            
            <form class="message-form">
                ${+form-content}
            </form>
            
    ${js}
        </body>
    </html>

jWidget SDK HTML-template is a simple HTML-file containing special tags "${...}". There are multiple kinds of these tags:

* `${js}` - insert `<script>` tag list to attach all JS files of this page
* `${css}` - insert `<link>` tag list to attach all CSS files of this page
* `${xxxx}` - insert a variable from [page config](jWidget-SDK-0.5-documentation.-Pages-config)
* `${+xxxx}` - insert another template
* `${?debug}`, `${?release}`, `{?end}` - selective insertion tag

# HTML-template tags

## ${js}

This variable is expanded to list of `<script>` tags to attach all JS files of the page.

## ${css}

This variable is expanded to list of `<link>` tags to attach all CSS files of the page.

## Custom variables ${xxxx}

Page template can contain arbitrary custom variables if they are defined in [page configuration file](jWidget-SDK-0.5-documentation.-Pages-config). Example:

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

## Template inclusion ${+xxxx}

Any tag `${+some-template}` in template will be expanded into contents of another template `some-template`. All tags inside template `some-template` will be correctly handled and expanded into corresponding HTML-fragments.

## Selective inclusion ${?xxxx}

If a fragment is wrapped into tags `${?debug} ... ${?end}`, it will be included into page output HTML file in debug mode only.

If a fragment is wrapped into tags `${?release} ... ${?end}`, it will be included into page output HTML file in release mode only.
