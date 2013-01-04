This instruction describes jWidget SDK setup in a project, which uses server-side dynamic HTML generation. PHP, JSP, ASP.Net and other template HTML engines are related here.

**Notice:** If you'll meet any difficulties during setup process, try to setup a [sample](Sample-with-PHP-bootstrap) first.

**Notice:** If pages of your application should be stored as plain HTML files, see instruction [jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap).

# 1. Prerequisites

The next programs are neccessary to setup jWidget SDK:

* PHP 5.2.9+
* JRE 7+

# 2. Download jWidget SDK

## 2.1. As Git remote repository

If you work with Git, it will be convenient for you to download jWidget SDK sources as remote repository:

    cd <your_repository>
    git remote add jwsdk git://github.com/enepomnyaschih/jwsdk.git
    git fetch jwsdk
    git merge jwsdk/master

After that, "jwidget" folder will appear in your repository. Now you'll need to push your changes to the server:

    git push origin master

Use next commands to update jWidget SDK:

    git fetch jwsdk
    git merge jwsdk/master

### 2.2. Download link

You can download last version of jWidget SDK from page [Downloads](https://github.com/enepomnyaschih/jwsdk/downloads) ("Download as zip" button).

Next, copy "jwidget" folder into your repository.

# 3. jWidget SDK configuration

## 3.1. Web content

"Web content" term means arbitrary JS, CSS, PHP-files, images, video and everything else that should be available to access via http(s) protocol. By default, web content folder is `jwidget/public`. You can find `.htaccess`, `jwsdk.js` and `jwsdk.min.js` files there. Please delete file `.htaccess` (it is neccessary for [native bootstrap](jWidget-SDK-0.3-documentation.-Native-bootstrap) only). Either move all your web content into `jwidget/public` folder, or open file `jwidget/build/config.json` and override `publicPath` option value to select another web content folder (for example, if you use Zend Framework, then it is convenient to select value `../../application/public`). Please copy `jwsdk.js` and `jwsdk.min.js` into web content folder if you've overridden it - they are neccessary for [dynamic scripts loading](jWidget-SDK-0.3-documentation.-Dynamic-scripts-loading).

*Further ahead* `application/public` *is considered web content folder*.

## 3.2. Global configuration

jWidget SDK will be creating HTML fragments for scripts and stylesheets attachment automatically for you. If you don't want these HTML fragments to be publicly accessible, please change `pagesUrl` option in [global configuration](jWidget-SDK-0.3-documentation.-Global-config) file. For instance, if you would like to locate them in `jwidget/html` folder, set next value:

    "pagesUrl" : "../html"

*Further ahead* `application/html` *is considered HTML fragments location*.

## 3.3. Packages configuration

You must group up all your JS and CSS files by packages. The algorithm is simple: in release build, every package will be merged and compressed into single MIN.JS file and single MIN.CSS file. Group up your files to minify amount of packages, but extract common parts of multiple web pages into separate packages. You should also extract sources of third-party libraries into separate packages.

**Notice:** If external library already has a compressed version, you don't need to create a package for it. Include sources into the package only.

Every package should be saved as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwidget/build/config/packages`. Package file format is described in article [Packages config](jWidget-SDK-0.3-documentation.-Packages-config).

## 3.4. HTML pages configuration

Every page of your application includes an own list of scripts and stylesheets. jWidget SDK builds a corresponding HTML fragment of `<link>` and `<script>` tags for each page to attach all neccessary scripts and stylesheets to the page. Such page configuration should be created as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwidget/build/config/pages`. See config format in article [Pages config](jWidget-SDK-0.3-documentation.-Pages-config). Since we don't need the fully-functional pages, but only HTML fragments for their inclusion into page, let's select `sources` template for all pages:

    "template" : "sources"

## 3.5. Scripts inclusion into pages

All you need to do is just to add a corrsponding `include` into your HTML template in PHP, JSP, ASN.Net or another technology format that is used in your project. Here is a sample for PHP.

Let PHP constant `APPLICATION_PATH` is set to `<path_to_repository>/application`. Then HTML template of your page `mypage` must look like:

    <html>
        <head>
            ...
    
    <?php include APPLICATION_PATH . '/html/mypage.html'; ?>
    
            ...
        </head>
        
        ...
    </html>

# 4. Build and run

Build should be performed from command line in directory `jwidget/build`.

Run script `debug.bat`/`debug.sh`/`php build.php debug` to build a debug version of application. If an error will occur, you'll see it in console and in file `build.log`. You'll get a folder `application/html` as a result of the build. It will contain neccessary HTML fragments.

Run script `release.bat`/`release.sh`/`php build.php release` to build a release version of application. If an error will occur, you'll see it in console and in file `build.log` or `yui.log`. You'll get a folder `application/html` as a result of the build. It will contain neccessary HTML fragments. Also you'll get a folder `application/public/build`. It will contain compressed resources with extensions `min.js` and `min.css`. Output HTML fragments will link to these compressed resources.

**Notice:** You should get used to build your project after every sources/configuration change.

# 5. Commit

`application/html` and `application/public/build` folders are recommended to add into ignore-list. If you haven't changed `publicPath` and `pagesUrl` parameters, then these folders are added to file `jwidget/.gitignore` already. You can commit everything after that.

Notice that JS and PHP parts are completely separated from each other. This is a significant advantage which simplifies two developers' interaction if they work on different technologies. So if you need to change something in JS code and add/remove a range of scripts, JS developer opens `jwidget/build/config` folder and reconfigures pages or packages. At the other hand, if you need to change something in PHP code, then it won't touch JS code at all. Moreover, JS developer can use debug mode for local builds to take advantage of debugging capabilities, and use release mode for live server builds to take advantage of great performance.

We've got only one constraint: PHP developer must build JS explicitly after each repository update on local box or live server. We recommend to include this operation into general script for application build, if one exists. It is a good practice to have general scripts for debug and release application builds. If a PHP developer is hungry for easiness, you can exclude output folders from repository and build release version before each commit.

# Next

* [jWidget SDK documentation](jWidget-SDK-0.3-documentation)
