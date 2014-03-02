**Notice:** If you'll meet any difficulties during setup process, try to setup a [sample](Sample-with-native-bootstrap) first.

**Notice:** If HTML of pages of your application are generated dynamically (via PHP, Zend Framework, ASP.Net etc.), see instruction [jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap).

**Notice:** This instruction is a continue of [jWidget SDK setup](jWidget-SDK-setup) article.

## 5.1. Web content

"Web content" term means arbitrary JS, CSS, PHP-files, images, video and everything else that should be available to access via http(s) protocol. By default, web content folder is `public`. You can find `.htaccess`, `jwsdk.js` and `jwsdk.min.js` files there. Either move all your web content into `public` folder, or open file `jwsdk-config/config.json` and override `publicPath` option value to select another web content folder. In this case, move `public` folder contents to your web content folder.

## 5.2. Web server configuration

Here is Apache configuration sample.

Configuration goals:

* Enable `mod_rewrite`
* Set DocumentRoot to `public` folder
* Allow `.htaccess` overrides

The same step by step:

1. Open folder `C:/Program Files/Apache Software Foundation/Apache2.2/conf` (default Apache setup folder)
1. Open file `httpd.conf` in any text editor (for instance, Notepad++)
1. Find line `#LoadModule rewrite_module modules/mod_rewrite.so` - delete the `#` at the left
1. Find line `DocumentRoot "some path"` - replace with `DocumentRoot "<path_to_repository>/public"`
1. Find line `<Directory "some path">` - replace with `<Directory "<path_to_repository>/public">`
1. In the same `<Directory>` fragment fine line `AllowOverride None` - replace with `AllowOverride All`
1. Save file
1. Click Apache icon in system tray once by left mouse button and select Apache 2.2 -> Restart
1. Verify configuration in your browser. For instance, file `jwsdk.js` must be accessible by link <http://localhost/jwsdk.js>

## 5.3. Packages configuration

You must group up all your JS and CSS files by packages. The algorithm is simple: in release build, every package will be merged and compressed into single MIN.JS file and single MIN.CSS file. Group up your files to minify amount of packages, but extract common parts of multiple web pages into separate packages. You should also extract sources of third-party libraries into separate packages.

**Notice:** If external library already has a compressed version, you don't need to create a package for it. Include sources into the package only.

Every package should be saved as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwsdk-config/packages`. Package file format is described in article [Packages config](jWidget-SDK-0.5-documentation.-Packages-config).

## 5.4. HTML templates configuration

Every template should be represented as a file with `html` extension in a folder or a subfolder of `jwsdk-config/templates`. See template file format in article [Page templates](jWidget-SDK-0.5-documentation.-Page-templates).

## 5.5. HTML pages configuration

Every page configuration should be created as file with UTF-8 encoding and `json` extension in a folder or a subfolder of `jwsdk-config/pages`. See config format in article [Pages config](jWidget-SDK-0.5-documentation.-Pages-config).

# 6. Build and run

Run script `debug` to build a debug version of application. If an error will occur, you'll see it in console and in file `build.log`. You'll get a folder `public/pages` as a result of the build. It will contain output HTML pages. Pages are available in web browser by URL `http://localhost/<page_name_without_extension>`. For instance, request <http://localhost/mypage> will open page `public/pages/mypage.html`.

Run script `release` to build a release version of application. If an error will occur, you'll see it in console and in file `build.log` or `yui.log`. You'll get a folder `public/pages` as a result of the build. It will contain output HTML pages. Also you'll get a folder `public/build`. It will contain compressed resources with extensions `min.js` and `min.css`. Output HTML pages will link to these compressed resources. The pages are available in web browser by URL `http://localhost/<page_name_without_extension>`.

**Notice:** You should get used to build your project after every sources/configuration change.

### More

* [Native bootstrap](jWidget-SDK-0.5-documentation.-Native-bootstrap)

# 7. Commit

If your project is hosted in Git, then you can easily commit everything. All temporary files and folders will be ignored thanks to `.gitignore` file presence.

Else add the files listed in `.gitignore` file to repository ignore-list manually.

# Next

* [jWidget SDK documentation](jWidget-SDK-0.5-documentation)
