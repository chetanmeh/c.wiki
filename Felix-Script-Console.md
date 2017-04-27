ScriptConsole is a Felix web console plugin which allows evaluation of scripts within the OSGi container. It is a port of the earlier plugin for [Sling](https://github.com/chetanmeh/c/wiki/Sling-Script-Console). 

* Support evaluation of script in any  e.g. Groovy, JavaScript, Ruby, Python etc. You would need to ensure that relevant language bundle is deployed
* Code editor with syntax highlighting support based on [CodeMirror](http://codemirror.net/) Javascript library
* Hot key support
* Execute remote testcase via evaluating test scripts

A collection of useful scripts is maintained in [this gist](https://gist.github.com/3748614)

### Usage
To directly try it out download and install [this][Bundle] bundle via Felix web console. After installing it you would see a new tab "Script Console" in [Felix Web Console](http://localhost:4502/system/console). The plugin screen provides a textarea to author script code. One can select the language via the given dropdown. The generated output is shown in pane below.

The script exposes following variables
* request - Current HttpServletRequest instance
* response - Current HttpServletResponse instance
* reader - Direct access to the Reader of the request - same as request.getReader(). Use it for reading the data of an HTTP request body. 
* out - Direct access to the PrintWriter of the response - same as response.getWriter(). Use it for writing to the HTTP response body. 
* osgi -  Provides convenience methods for scripts, mainly osgi.getService(foo.bar.Service.class) to retrieve OSGi services available in OSGi Container (Class notation depending on scripting language). 
* bundleContext - OSGi BundleContext instance for the script console plugin bundle. Can be used to access the OSGi runtime

So simplest script that can work is 

```
out.println ("Hello world!!");
```
Note - For JavaScript you would need to select "ECMAScript" and not "JavaScript Template"

Following hotkeys work
* Ctrl+F9 - Execute the script
* Ctrl+q - Clear the output

To try out Groovy scripts just install the [Groovy Bundle](http://repo1.maven.org/maven2/org/codehaus/groovy/groovy-all/1.8.6/groovy-all-1.8.6.jar)

### Highlighting
It uses excellent [CodeMirror](http://codemirror.net/) Javascript library for performing syntax highlighting. Currently it packages syntax files for Groovy and JavaScript. 

Apparently this library can be used in Apache Project as per [this]
[Apache Legal] thread

### Source Code
The code is available under https://github.com/chetanmeh/felix-script-console 

### HTTP API
The plugin can also be invoked by making POST request. It supports following parameters

* **code**- Script content. Can be norm form data or a multi part content
* **lang** - Language extension. You can determine the supported extension by checking the http://localhost:4502/system /console/config/slingscripting.txt url which displays information about the registered script engines
    * Groovy - groovy
    * JavaScript - esp
* **responseContentType** - Mime type for the response (optional)

If any exception occurs while evaluating the script then it would return the exception message with status set to 500. Scripts can control what output they want to emit.

### Script based testing
One can use the Script console API to invoke remote test which make use of scripts. Lets take a usecase. 

> The Sling [ResourceResolverFactory](http://sling.apache.org/apidocs/sling6/org/apache/sling/api/resource/ResourceResolverFactory.html) creates a ResourceResolver based on authenticationInfo passed. Any extra attribute passed in the authenticationInfo map can later be accessed via resourceResolver.getAttribute call. So we need to test that any such attribute passed initially is available later

Such a scenario can be tested via integration test. Typically you would create a [testcase bundle](http://sling.apache.org/site/sling-testing-tools.html) and deploy it and execute it through a client. However that cycle can be made faster if the client can just execute a script in container and access such services directly. Such an approach would require

1. Creating a test client which can send a post request. 
2. Test script which is sent as part of first call

This first part can be simplified via custom runner which can pickup a script based on some convention and invoke it directly

#### Java TestClient
```java
package org.apache.sling.scripting.console;

import org.apache.http.entity.mime.MultipartEntity;
import org.apache.http.entity.mime.content.InputStreamBody;
import org.apache.http.entity.mime.content.StringBody;
import org.apache.http.impl.client.DefaultHttpClient;
import org.apache.sling.testing.tools.http.RequestBuilder;
import org.apache.sling.testing.tools.http.RequestExecutor;
import org.junit.Test;

public class ConsoleTestClient {
    private DefaultHttpClient httpClient = new DefaultHttpClient();
    private RequestExecutor executor = new RequestExecutor(httpClient);

    @Test
    public void testResourceResolver() throws Exception {
        final RequestBuilder rb = new RequestBuilder("http://localhost:4502");

        final MultipartEntity entity = new MultipartEntity();
                                
        // Add Sling POST options
        entity.addPart("lang", new StringBody("esp"));
        entity.addPart("code", new InputStreamBody(getClass().getResourceAsStream("/test.js"), "test.js"));
        executor.execute(
                rb.buildPostRequest("/system/console/scriptconsole.json")
                 .withEntity(entity)
                 .withCredentials("admin","admin")
            ).assertStatus(200);
    }
}
```

#### Test Script in JavaScript
Where test.js is
```javascript

function AssertException(message) { this.message = message; }
AssertException.prototype.toString = function () {
  return 'AssertException: ' + this.message;
}

function assert(exp, message) {
  if (!exp) {
    throw new AssertException(message);
  }
}


var resourceResolverFactory = osgi.getService(Packages.org.apache.sling.api.resource.ResourceResolverFactory);
var authInfo = new java.util.HashMap()
authInfo.put("user.name","admin")
authInfo.put("user.password",new java.lang.String("admin").toCharArray())
authInfo.put("foo","bar")


assert(resourceResolverFactory != null, "Factory cannot be null");
var resourceResolver = resourceResolverFactory.getResourceResolver(authInfo)
assert(resourceResolver.getAttribute("foo") == "bar", 'Object is null');
```
#### Test Script in Groovy
Same test in Groovy (much simpler!!) can be written as

```groovy
import org.apache.sling.api.resource.ResourceResolverFactory

def resourceResolverFactory = sling.getService(ResourceResolverFactory.class);
def authInfo = [
        (ResourceResolverFactory.USER):"admin",
        (ResourceResolverFactory.PASSWORD):"admin",
        foo:"bar",
]
def resourceResolver = resourceResolverFactory.getResourceResolver(authInfo)
assert resourceResolver.getAttribute("foo") == "bar"
```
We would need to change the client to use lang as 'groovy'

Also if there is an assertion failure say when attribute is not bar then following exception can be seen on console

```
Assertion failed: 

assert resourceResolver.getAttribute("foo") == "bar1"
       |                |                   |
       |                bar                 false
       org.apache.sling.jcr.resource.internal.JcrResourceResolver@214872ea

	at org.codehaus.groovy.runtime.InvokerHelper.assertFailed(InvokerHelper.java:386)
	at org.codehaus.groovy.runtime.ScriptBytecodeAdapter.assertFailed(ScriptBytecodeAdapter.java:658)
```


### Screenshots
#### Simple script
![Script Console](http://chetanmeh.github.com/images/script-console.png)
#### Getting bundle information
![Script Console](http://chetanmeh.github.com/images/script-console-felix.png)

### ToDo list

* Add support for executing selected portion of script


[Apache Legal]:http://mail-archives.apache.org/mod_mbox/www-legal-discuss/200901.mbox/%3C49817894.5070805@apache.org%3E "Apache Legal thread"
[Bundle]:http://central.maven.org/maven2/org/apache/sling/org.apache.sling.scripting.console/1.0.0/org.apache.sling.scripting.console-1.0.0.jar