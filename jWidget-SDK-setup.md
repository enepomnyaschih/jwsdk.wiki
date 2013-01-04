Setup process is dependent on a bootstrap that you would like to use.

1. If all application pages should be represented as plain HTML files, see [jWidget SDK setup with native bootstrap](jWidget-SDK-setup-with-native-bootstrap)
1. If all application pages' HTML is generated dynamically (via PHP, Zend Framework, ASP.Net etc.), see [jWidget SDK setup without native bootstrap](jWidget-SDK-setup-without-native-bootstrap)

Apparently, jWidget SDK is purposed to optimize web-application pages loading perfectly. This goal is reachable only if two conditions are met:

* All scripts and stylesheets are cached on the client
* All scripts and stylesheets are compressed

jWidget SDK is based on both methods, and it results in great performance improvement. Developer just needs to configure jWidget SDK correctly.

So, if you would like your pages to be cached correctly, they must be stored on the server as plain HTML files (see condition 1).

But if you use PHP, JSP, ASP.Net or another dynamic server-side template-based HTML generator, then you won't have a chance to provide correct client-side page caching. Every request to the server will trigger an entire process to be executed, and it will return an output HTML as a result. This strategy interrupts client-side caching by definition and moreover it increases server load. Nevertheless, other jWidget SDK advantages (two build modes, scripts and stylesheets compression, static resource attachment, synamic script loading) will be still available (see setup instruction 2).
