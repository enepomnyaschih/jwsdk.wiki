This instruction describes jWidget SDK setup in a project, which uses server-side dynamic HTML generation. PHP, JSP, ASP.Net and other template HTML engines are related here.

**Notice:** If you'll meet any difficulties during setup process, try to setup a [sample](Sample-with-PHP-bootstrap) first.

**Notice:** If pages of your application should be stored as plain HTML files, see instruction [jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap).

**Notice:** This instruction is a continue of [jWidget SDK setup](jWidget-SDK-setup) article.

## 5.1. Web content

"Web content" term means arbitrary JS, CSS, PHP-files, images, video and everything else that should be available to access via http(s) protocol. By default, web content folder is `public`. You can find `.htaccess`, `jwsdk.js` and `jwsdk.min.js` files there. Please delete file `.htaccess` (it is neccessary for [native bootstrap](jWidget-SDK-0.4-documentation.-Native-bootstrap) only). Either move all your web content into `public` folder, or open file `jwsdk-config/config.json` and override `publicPath` option value to select another web content folder. In this case, move `public` folder contents to your web content folder.

## 5.2. Global configuration

jWidget SDK will be creating HTML fragments for scripts and stylesheets attachment automatically for you. Since you don't want these HTML fragments to be publicly accessible, please change `pagesUrl` option in [global configuration](jWidget-SDK-0.4-documentation.-Global-config) file. For instance, if you would like to locate them in `jwsdk-html` folder, set next value:

    "pagesUrl" : "../jwsdk-html"

*Further ahead* `jwsdk-html` *is considered HTML fragments location*.

## 5.3. Packages configuration

You must group up all your JS and CSS files by packages. The algorithm is simple: in release build, every package will be merged and compressed into single MIN.JS file and single MIN.CSS file. Group up your files to minify amount of packages, but extract common parts of multiple web pages into separate packages. You should also extract sources of third-party libraries into separate packages.

**Notice:** If external library already has a compressed version, you don't need to create a package for it. Include sources into the package only.

Every package should be saved as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwsdk-config/packages`. Package file format is described in article [Packages config](jWidget-SDK-0.4-documentation.-Packages-config).

## 5.4. HTML pages configuration

Every page of your application includes an own list of scripts and stylesheets. jWidget SDK builds a corresponding HTML fragment of `<link>` and `<script>` tags for each page to attach all neccessary scripts and stylesheets to the page. Such page configuration should be created as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwsdk-config/pages`. See config format in article [Pages config](jWidget-SDK-0.4-documentation.-Pages-config). Since we don't need the fully-functional pages, but only HTML fragments for their inclusion into page, let's select `sources` template for all pages:

    "template" : "sources"

## 5.5. Scripts inclusion into pages

All you need to do is just to add a corresponding `include` into your HTML template in PHP, JSP, ASN.Net or another technology format that is used in your project. Here is a sample for PHP.

Let PHP constant `APPLICATION_PATH` contains path to repository. Then HTML template of your page `mypage` must look like:

    <html>
        <head>
            ...
    
    <?php include APPLICATION_PATH . '/jwsdk-html/mypage.html'; ?>
    
            ...
        </head>
        
        ...
    </html>

# 6. Build and run

Run script `debug` to build a debug version of application. If an error will occur, you'll see it in console and in file `build.log`. You'll get a folder `jwsdk-html` as a result of the build. It will contain neccessary HTML fragments.

Run script `release` to build a release version of application. If an error will occur, you'll see it in console and in file `build.log` or `yui.log`. You'll get a folder `jwsdk-html` as a result of the build. It will contain neccessary HTML fragments. Also you'll get a folder `public/build`. It will contain compressed resources with extensions `min.js` and `min.css`. Output HTML fragments will link to these compressed resources.

**Notice:** You should get used to build your project after every sources/configuration change.

# 7. Commit

`jwsdk-html` folder is recommended to add into ignore-list. You can commit everything after that.

Notice that JS and PHP parts are completely separated from each other. This is a significant advantage which simplifies two developers' interaction if they work on different technologies. So if you need to change something in JS code and add/remove a range of scripts, JS developer opens `jwsdk-config` folder and reconfigures pages or packages. At the other hand, if you need to change something in PHP code, then it won't touch JS code at all. Moreover, JS developer can use debug mode for local builds to take advantage of debugging capabilities, and use release mode for live server builds to take advantage of great performance.

We've got only one constraint: PHP developer must build JS explicitly after each repository update on local box or live server. We recommend to include this operation into general script for application build, if one exists. It is a good practice to have general scripts for debug and release application builds. If a PHP developer is hungry for easiness, you can exclude output folders from repository and build release version before each commit.

# Next

* [jWidget SDK documentation](jWidget-SDK-0.4-documentation)
