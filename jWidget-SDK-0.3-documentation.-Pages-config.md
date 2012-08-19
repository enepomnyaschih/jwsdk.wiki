[<< jWidget SDK 0.3 documentation](jWidget-SDK-0.3-documentation)

The main goal of building a project based on jWidget SDK is a creation of HTML-files for your application pages, or HTML-fragments for JS and CSS files attachment. You must create a config UTF-8 encoded JSON-file in folder `jwidget/build/config/pages` for every page o your application. In process of build, an HTML-file in folder `jwidget/public/pages` will be created for every page in your application.

If you use the [native bootstrap](jWidget-SDK-0.3-documentation.-Native-bootstrap), then URL of your page corresponds to path of config file. For example, if you want to create a page `http://localhost/sample/application`, you need to create a config file `jwidget/build/config/pages/sample/application.json`. You can create a config file `jwidget/build/config/pages/index.json` to create a home page `http://localhost`.

### More

* [Native bootstrap](jWidget-SDK-0.3-documentation.-Native-bootstrap)
* [Compilation output files](jWidget-SDK-0.3-documentation.-Compilation-output-files)

There are no any page config files in standard jWidget SDK download, so you must create them from scratch based on documentation and samples. Here is a sample page config:

    {
        "template"   : "base",
        "package"    : "homepage",
        "outputName" : "homepage.vm",
        "title"      : "Sample jWidget SDK based application"
    }

All parameters are optional. Other arbitrary parameters are allowed too, if they are included into selected [page template](jWidget-SDK-0.3-documentation.-Page-templates) (here, `title` is such an arbitrary parameter).

# Page config parameters description

## template

Defines a name of HTML-template for this page. Templates are located in a folder `jwidget/build/config/templates` and can be selected next way

    "template" : "sample/base" // select template jwidget/build/config/templates/sample/base.html

You can skip HTML-template definition. In this case, all packages of this page wll be built successfully, but output HTML-file of the page won't be created. You can use this to develop your JavaScript-library.

### More

* [Page templates](jWidget-SDK-0.3-documentation.-Page-templates)

## package

Name of a root page package. The page will contain JS and CSS files of the root package and all its dependencies. The packages are located in a folder `jwidget/build/config/packages` and can be selected next way

    "package" : "sample/base" // select package jwidget/build/config/packages/sample/base.json

The parameter is optional. By default, page doesn't have any JS and CSS-files attached.

### More

* [Packages config](jWidget-SDK-0.3-documentation.-Packages-config)

## outputName

Output file name relative to `pagesUrl`.

    "outputName" : "homepage.vm"

Parameter is optional. By default, output file has a name of config file and has `html` extension.

### More

* [Compilation output files](jWidget-SDK-0.3-documentation.-Compilation-output-files)

## Custom variables

All page config parameters besides `template`, `package` and `outputName` are custom. Those are arbitrary strings which will be inserted into corresponding locations of [page template](jWidget-SDK-0.3-documentation.-Page-templates).

    {
        "template" : "base",
        "package"  : "homepage",
        
        // Next parameters are custom
        "param1"   : "value1",
        "param2"   : "value2"
    }

Custom parameters are dependent on a selected page template. For example, template `redirect` from standard jWidget SDK download contains custom variable `redirect`, which defines an URL for redirection to another page. You must assign this variable in `redirect` parameter of page config, if `redirect` template is selected:

    {
        "template" : "redirect",
        "redirect" : "/application"  // custom parameter, redirect to page /application
    }

### More

* [Page templates](jWidget-SDK-0.3-documentation.-Page-templates)
