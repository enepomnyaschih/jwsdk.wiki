[<< jWidget SDK 0.5 documentation](jWidget-SDK-0.5-documentation)

The main goal of building a project based on jWidget SDK is attachment of JS and CSS file to the pages of your application. Pages are configured in folder `jwsdk-config/pages`.

If your application is based on PHP, then you must specify [package name](jWidget-SDK-0.5-documentation.-Packages-config) only in page configuration:

    {
        "package" : "homepage"
    }

If your application is based on plain HTML files, then you must specify [page template name](jWidget-SDK-0.5-documentation.-Page-templates) and parameters of this template as well:

    {
        "package"  : "homepage",
        "template" : "base",
        "title"    : "Sample jWidget SDK based application" // template parameter
    }

If you don't like output file default name, you can change it explicitly:

    {
        "package"    : "homepage",
        "template"   : "base",
        "title"      : "Sample jWidget SDK based application",
        "outputName" : "homepage.vm"
    }

All parameters are optional. Other arbitrary parameters are allowed if they are included in [page template](jWidget-SDK-0.5-documentation.-Page-templates) (here, `title` is such an arbitrary parameter).

## package

Name of a root page [package](jWidget-SDK-0.5-documentation.-Packages-config). The page will contain JS and CSS files of the root package and all its dependencies. The packages are located in a folder `jwsdk-config/packages` and can be selected next way

    "package" : "sample/base" // select package jwsdk-config/packages/sample/base.json

The parameter is optional. By default, page doesn't have any JS and CSS-files attached.

## template

If your application is based on plain HTML files, this parameter defines a name of [HTML template](jWidget-SDK-0.5-documentation.-Page-templates) for this page. Templates are located in a folder `jwsdk-config/templates` and can be selected next way

    "template" : "sample/base"       // select template jwsdk-config/templates/sample/base.html
    "template" : "sample/base.phtml" // arbitrary extension is allowed

Parameter is optional. By default, output HTML file won't be created.

## outputName

Output file name relative to `pagesUrl`.

    "outputName" : "homepage.vm"

Parameter is optional. By default, output file has a name of config file and has `html` extension.

## Custom variables

All page config parameters besides ones above are custom. Those are arbitrary strings which will be inserted into corresponding locations of [page template](jWidget-SDK-0.5-documentation.-Page-templates).

    {
        "template" : "base",
        "package"  : "homepage",
        
        // Next parameters are custom
        "param1"   : "value1",
        "param2"   : "value2"
    }
