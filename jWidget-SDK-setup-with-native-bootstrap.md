**Notice:** If you'll meet any difficulties during setup process, try to setup a [sample](Sample-with-native-bootstrap) first.

**Notice:** If HTML of pages of your application are generated dynamically (via PHP, Zend Framework, ASP.Net etc.), see instruction [jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap).

# 1. Prerequisites

The next programs are neccessary to setup jWidget SDK:

* JRE 7+
* Apache 2.2+
* PHP 5.2.9+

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

"Web content" term means arbitrary JS, CSS, PHP-files, images, video and everything else that should be available to access via http(s) protocol. By default, web content folder is `jwidget/public`. You can find `.htaccess`, `jwsdk.js` and `jwsdk.min.js` files there. Either move all your web content into `jwidget/public` folder, or open file `jwidget/build/config.json` and override `publicPath` option value to select another web content folder.

## 3.2. Конфигурация Apache

If you have nice Apache configuration skill, then you must enable `mod_rewrite`, specify document root and allow `.htaccess` overrides. You'll be able to modify `.htaccess` file later to override routing rules.

If previous paragraph is a real mess for you, I'll try to describe it in details. I'm able to configure Apache on Windows only, and here is the instruction:

1. Open folder `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (default Apache setup folder)
1. Open file `httpd.conf` in any text editor (for instance, Notepad++)
1. Find line `#LoadModule rewrite_module modules/mod_rewrite.so` - delete the `#` at the left
1. Find line `DocumentRoot "some path"` - replace with `DocumentRoot "<path_to_repository>/jwidget/public"`
1. Find line `<Directory "some path">` - replace with `<Directory "<path_to_repository>/jwidget/public">`
1. In the same `<Directory>` fragment fine line `AllowOverride None` - replace with `AllowOverride All`
1. Save file
1. Click Apache icon in system tray once by left mouse button and select Apache 2.2 -> Restart
1. Verify configuration in your browser. For instance, file `jwsdk.js` must be accessible by link <http://localhost/jwsdk.js>

## 3.3. Packages configuration

You must group up all your JS and CSS files by packages. The algorithm is simple: in release build, every package will be merged and compressed into single MIN.JS file and single MIN.CSS file. Group up your files to minify amount of packages, but extract common parts of multiple web pages into separate packages. You should also extract sources of third-party libraries into separate packages.

**Notice:** If external library already has a compressed version, you don't need to create a package for it. Include sources into the package only.

Every package should be saved as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwidget/build/config/packages`. Package file format is described in article [Packages config](jWidget-SDK-0.3-documentation.-Packages-config).

## 3.4. HTML templates configuration

Every template should be represented as a file with `html` extension in a folder or a subfolder of `jwidget/build/config/templates`. See template file format in article [Page templates](jWidget-SDK-0.3-documentation.-Page-templates).

## 3.5. HTML pages configuration

Every page configuration should be created as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwidget/build/config/pages`. See config format in article [Pages config](jWidget-SDK-0.3-documentation.-Pages-config).

# 4. Build and run

Build should be performed from command line in directory `jwidget/build`.

Run script `debug.bat`/`debug.sh`/`php build.php debug` to build a debug version of application. If an error will occur, you'll see it in console and in file `build.log`. You'll get a folder `jwidget/public/pages` as a result of the build. It will contain output HTML pages. Pages are available in web browser by URL `http://localhost/<page_name_without_extension>`. For instance, request <http://localhost/mypage> will open page `jwidget/public/pages/mypage.html`.

Run script `release.bat`/`release.sh`/`php build.php release` to build a release version of application. If an error will occur, you'll see it in console and in file `build.log` or `yui.log`. You'll get a folder `jwidget/public/pages` as a result of the build. It will contain output HTML pages. Also you'll get a folder `jwidget/public/build`. It will contain compressed resources with extensions `min.js` and `min.css`. Output HTML pages will link to these compressed resources. The pages are available in web browser by URL `http://localhost/<page_name_without_extension>`.

**Notice:** You should get used to build your project after every sources/configuration change.

### More

* [Native bootstrap](jWidget-SDK-0.3-documentation.-Native-bootstrap)

# 5. Web service interaction

If your JS interacts with web server via requests, then you'll meet a problem that all requests without extension are treated as requests to static HTML pages in `jwidget/public/pages` folder. There are two way to fix this issue:

* Use web service files with extension. For instance, simple PHP will be available. But Zend Framework and Java Restlet won't let you do this because they introduce own routing rules which take requests without extension, and file `.htaccess` will interrupt this process
* Modify file `.htaccess` so that some URL prefix (for instance, `/api`) will cause redirection to web service. You need nice skill of Apache configuration to provide such behavior

# 6. Commit

If your project is hosted in Git, then you can easily commit everything. All temporary files and folders will be ignored thanks to `jwidget/.gitignore` file presence.

# Next

* [jWidget SDK documentation](jWidget-SDK-0.3-documentation)
