[<< jWidget SDK 0.3 documentation](jWidget-SDK-0.3-documentation)

The output files appear in process of jWidget SDK based application build. You can find them in contents of `jwidget/.gitignore` file. You'll find the next files and folders there:

    build/build.log
    build/yui.log
    build/temp
    public/build
    public/pages

Let's describe these files in details.

## 6.1. build/build.log, build/yui.log

Compilation logs. First log replicates all messages printed into console. You'll find here compilation dates, info about compilation process and messages about all occured errors. Second log contains last errors of YUICompressor. If YUICompressor will run into any errors, you'll see a link to this log in main build log.

## 6.2. build/temp/buildcache.json

jWidget SDK stores info about last release build here. The main purpose of this file is to prevent excessive package rebuilding if this package wasn't modified since last release build.

## 6.3. build/temp/merge

Temporary folder. Intermediate files of release build are created here. These files are made as merged versions of all source files in corresponding [package](jWidget-SDK-0.3-documentation.-Packages-config). These files will be compressed by YUICompressor later.

## 6.4. public/build/packages

The compressed scripts and stylesheets of the [package](jWidget-SDK-0.3-documentation.-Packages-config) are created here. You'll find several small files with `min.js` and `min.css` extensions here after release build. If jWidget SDK is configured to support [dynamic scripts loading](jWidget-SDK-0.3-documentation.-Dynamic-scripts-loading), then additional header files `header.debug.js` and `header.release.js` will be created for each package here and these files will contain metainfo for dynamic scripts loading.

## 6.4. public/build/resources

Add [resources](jWidget-SDK-0.3-documentation.-Resources-attachment) are converted to JS-files in this folder in process of build.

## 6.5. public/pages

Final destination of compilation process. You'll find output [HTML pages](jWidget-SDK-0.3-documentation.-Pages-config) here. Page size is dependent on compilation mode. It means that different HTML files will appear here in result of `debug.bat` and `release.bat` run.
