[<< jWidget SDK documentation](jWidget-SDK-documentation)

It is possible to configure jWidget SDK to obfuscate your JS code efficiently. The obfuscation approach is similar to Google Closure Compiler's advanced optimizations, but it is adjusted to jWidget SDK development workflow.

To start things off, open `templates/obfuscation` folder in jWidget SDK installation directory and copy fields of `config.json` file located there into this file in your project. Read comments in this file for more info.

Obfuscation configuration requires some effort from you. You must define obfuscation ignore-list to prevent obfuscation of third-party library members. To help you, we've involved a library of such ignore-lists for native browser API, jQuery framework and jWidget framework. You can find it in `Obfuscation Members` folder in jWidget SDK installation directory.
