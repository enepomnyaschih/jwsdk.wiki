[Русский](ru)

# jWidget SDK

----

jWidget SDK is the universal JavaScript-project building tool based on a range of simple configuration JSON-files.

jWidget SDK capabilities:

- Two building modes: debug and release
- JavaScript and CSS merging and compression in release building mode
- Embedding of smaller images/fonts as base64-encoded data URI in CSS files
- JSON, HTML and TXT-files conversion into JavaScript for static attachment to the page
- 3 page processors: complete HTML files; HTML fragments for JS and CSS attachment in PHP/JSP/ASP etc.; JSON files with JS and CSS listings
- Static and dynamic loading of JS and CSS
- Browser cache management (file is reloaded after modification)
- CSS preprocessors support: [Sass/Scss](http://sass-lang.com/), [LESS](http://lesscss.org/), [Stylus](http://learnboost.github.io/stylus/)

jWidget SDK is a PHP-script to be executed from command line. Steps to build jWidget SDK project:

1. Group up source files into packages
1. Define package dependencies
1. Configure application pages, attach the packages

Now, you can build your application via command line.

    jwsdk <mode> <path_to_config.json>

In "debug" mode, you'll get a fully-functional web application. The application will be based on source JS and CSS files, so you'll be able to debug it. Sass/Scss, LESS and Stylus files will be converted to CSS and attached to the pages.

In "release" mode, you'll get the same web application. The difference is that your application will be based on the merged and compressed JS and CSS files, so your application will experience the best loading and running performance.

----

jWidget SDK fits for development of any web application's client side. jWidget SDK doesn't depend on any third party libraries and frameworks. jWidget SDK manages your pages' optimization and loading process completely. jWidget SDK splits client and server sides of your application, and it makes team development easier and fun. There is a lot of benefits - start using jWidget SDK right now!

_Project license - LGPL._

_Current version: 0.5 (Mar 2, 2014)_

_Please send all comments, suggestions, bug reports in the project and in the documentation to project email - jwidgetproject@gmail.com_

_jWidget SDK parses UTF-8 encoded files correctly only._

# What's next:

* [Compare jWidget SDK architecture with other JavaScript architectures](Compare-jWidget-SDK-architecture-with-other-JavaScript-architectures)
* [Setup instruction](jWidget-SDK-setup)
* [Documentation](jWidget-SDK-0.5-documentation)
