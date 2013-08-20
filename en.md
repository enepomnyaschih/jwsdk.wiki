[Русский](ru)

# jWidget SDK

----

jWidget SDK is the universal JavaScript-project building tool based on a range of simple configuration JSON-files.

jWidget SDK capabilities:

- Two building modes: debug and release
- JavaScript and CSS merging and compression in release building mode
- JSON, HTML and TXT-files conversion into JavaScript for static attachment to the page
- HTML-files building with attached JS and CSS-files for static page loading
- HTML-fragmenta of attached JS and CSS-files building for dynamic page generation
- JS and CSS-files' packages static and dynamic loading
- Browser cache management (file is reloaded after modification)
- CSS preprocessors support: [Sass/Scss](http://sass-lang.com/), [LESS](http://lesscss.org/), [Stylus](http://learnboost.github.io/stylus/)

jWidget SDK is a PHP-script to be executed from command line. Steps to build jWidget SDK project:

1. Group up source files into packages
1. Define package requirements
1. Create HTML-templates for your pages (optional)
1. Configure application pages and attach the packages

Now, you can build your application via command line.

*Debug version building*

    debug.bat

    ./debug.sh

You'll get fully-functional web application in result of debug version building. The application will be based on source JS and CSS files, so you'll be able to debug it. Sass/Scss, LESS and Stylus files will be converted to CSS and attached to the pages.

*Release version building*

    release.bat

    ./release.sh

You'll get the same web application in result of release version building. The differenceis that your application will be based on merged and compressed JS and CSS-files variation, so your application will experience the best loading and running performance.

----

jWidget SDK fits for development of any web application's client side. jWidget SDK doesn't depend on any foreign libraries and frameworks. jWidget SDK manages your pages' optimization and loading process completely. jWidget SDK splits client and server sides of your application, and it makes team development easier and fun. There is a lot of benefits - start using jWidget SDK right now!

_Project license - LGPL._

_Current version: 0.4.3 (Aug 20, 2013)_

_Please send all comments, suggestions, bug reports in the project and in the documentation to project email - jwidgetproject doggie gmail dot com_

_jWidget SDK parses UTF-8 encoded files correctly only._

# What's next:

* [Compare jWidget SDK architecture with other JavaScript architectures](Compare-jWidget-SDK-architecture-with-other-JavaScript-architectures)
* [Samples](Samples)
* [Setup instruction](jWidget-SDK-setup)
* [Documentation](jWidget-SDK-0.4-documentation)
* [Next versions predictions](Next-versions-predictions)
