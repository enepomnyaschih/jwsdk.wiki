jWidget SDK 0.4 setup instruction.

# 1. Prerequisites

The next programs are neccessary to setup jWidget SDK:

* JRE 7+
* PHP 5.2.9+

# 2. Download jWidget SDK

You can download the last version of jWidget SDK from the page [Downloads](https://github.com/enepomnyaschih/jwsdk/downloads) ("Download as zip" button).

Extract the archive into arbitrary folder on your disk.

# 3. Environment variable

Set environment variable JWSDK_HOME to path to jWidget SDK. This folder must contain "build.php" file. Don't type leading slash. Examples:

* Windows: `c:\Documents and Settings\user\jwsdk`
* Unix: `/etc/jwsdk`

# 4. Copy project template

Open jWidget SDK folder and copy contents of `project_template` folder into your project repository. Folder contents:

* Folder `jwsdk-config` contains jWidget SDK base configuration files
* Folder `public` is considered web server DocumentRoot. If DocumentRoot of your project is already set to another folder, then copy contents of `public` folder there or override `publicPath` option in [global configuration](jWidget-SDK-0.4-documentation.-Global-config) file `jwsdk-config/config.json`. If `.htaccess` file exists already, then resolve this conflict later
* File `.gitignore` contains list of temporary files/folders paths, that will be created in process of jWidget SDK project build. These files and folders are recommended to add into repository ignore-list. If `.gitignore` file exists already in repository root, then just merge them together
* Simple single-line scripts `debug.bat`, `debug.sh`, `release.bat` and `release.sh` for debug and release build of the project in various environments

# 5. Project configuration

Setup process is dependent on a bootstrap that you would like to use.

1. If all application pages should be represented as plain HTML files, see [jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap)
1. If all application pages' HTML is generated dynamically (via PHP, Zend Framework, ASP.Net etc.), see [jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap)

Apparently, jWidget SDK is purposed to optimize web-application pages loading perfectly. This goal is reachable only if two conditions are met:

* All scripts and stylesheets are cached on the client
* All scripts and stylesheets are compressed

jWidget SDK is based on both methods, and it results in great performance improvement. Developer just needs to configure jWidget SDK correctly.

So, if you would like your pages to be cached correctly, they must be stored on the server as plain HTML files (see condition 1).

But if you use PHP, JSP, ASP.Net or another dynamic server-side template-based HTML generator, then you won't have a chance to provide correct client-side page caching. Every request to the server will trigger an entire process to be executed, and it will return an output HTML as a result. This strategy interrupts client-side caching by definition and moreover it increases server load. Nevertheless, other jWidget SDK advantages (two build modes, scripts and stylesheets compression, static resource attachment, dynamic script loading) will be still available (see setup instruction 2).
