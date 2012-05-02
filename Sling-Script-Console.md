ScriptConsole is a Felix web console plugin which allows evaluation of scripts within the Sling container. It makes use of existing Sling scripting support to evaluate the scripts. 

* Support evaluation of script in any language as supported by Sling e.g. Groovy, JavaScript, Ruby, Python etc. You would need to ensure that relevant language bundle is deployed
* Code editor with syntax highlighting support based on [CodeMirror](http://codemirror.net/) Javascript library
* Hot key support
* Execute remote testcase via evaluating test scripts

To directly try it out download and install [this][Bundle] bundle via Felix web console

### Highlighting
It uses excellent [CodeMirror](http://codemirror.net/) Javascript library for performing syntax highlighting. Currently it packages syntax files for Groovy and JavaScript. 

Apparently this library can be used in Apache Project as per [this]
[Apache Legal] thread

### Source Code
The code is available under [Script Console branch](https://github.com/chetanmeh/sling/tree/script-console). The changes done can be seen [here](https://github.com/chetanmeh/sling/compare/script-console) 

### Screenshots
#### Simple script
![Script Console](http://chetanmeh.github.com/images/script-console.png)
#### Getting bundle information
![Script Console](http://chetanmeh.github.com/images/script-console-felix.png)



[Apache Legal]:http://mail-archives.apache.org/mod_mbox/www-legal-discuss/200901.mbox/%3C49817894.5070805@apache.org%3E "Apache Legal thread"
[Bundle]:http://chetanmeh.github.com/binary/org.apache.sling.scripting.console-1.0.0-SNAPSHOT.jar