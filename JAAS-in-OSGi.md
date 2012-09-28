>Authors Note - All details mentioned below are currently not part of Felix Project. It is being discussed in Felix Dev mailing list. Refer to [Simplify JAAS usage in OSGi](http://markmail.org/thread/6k2lw6ieczyy5db2) thread for the relevant discussion

Using JAAS in OSGi environment is tricky because of classloading issues. Some effort has been done to enable usage of JAAS in OSGi. 

1. [JAAS support in Apache Karaf][karaf] possibly based on [Guillaume Nodet implementation](http://gnodet.blogspot.in/2008/05/jaas-in-osgi.html)
2. Proposal by Stefan Vladov in the [presentation][stefan-pres] given by him at [OSGi Community Event 2011](http://www.osgi.org/CommunityEvent2011/HomePage). 

Refer to Jukka Zitting's [blog entry](http://blogs.adobe.com/jzitting/jaas-authentication-and-osgi/) for more details.

This document would describe a possible solution along with an implementation. It is primarily based on second approach and borrows some features from Karaf implementation.  This POC is done to enable better integration of Jackrabbit authentication logic in Sling based OSGi env. Refer to [[Jaas in OSGi with Jackrabbit and Sling|Jaas in OSGi with Jackrabbit and Sling]] for more details around Sling and Jackrabbit parts. The core JAAS support however has no dependency on Sling or Jackrabbit and can be used in other OSGi env

## Features Supported
This solution supports following features

1. It can work both in Standalone and AppServer deployments i.e. in those environment where global JAAS configuration might be used by other applications and our usage of JAAS should not affect them
2. It enables usage of OSGi Configuration support to dynamically configure the login modules.
3. It allows LoginModule instances to be created via factories registered in OSGi Service Registry
4. It does not require the client to depend on any OSGi API
5. It works well with the dynamic nature of the OSGi env
6. Implementation depends only on Core OSGi API and ConfigAdmin (RFC 104)

##High level approach
The basic problem with JAAS (in default form) is that it creates the LoginModule instance on its own. This poses problem in OSGi env as the client bundle does not have the visibility of all the required LoginModule classes.

A typical use of JAAS login looks like below

```Java
    // let the LoginContext instantiate a new Subject
    LoginContext lc = new LoginContext("entryFoo");
    lc.login();
```

In this mode the `LoginContext` would access the global JAAS `Configuration` internally via `Configuration.getConfiguration()`. In Sun JDK implementation the `Configuration` would then look for the a config file as defined via `java.security.auth.login.config` system property. This config is global and users are expected to add there own config as part of Realm in the config file. It was possible to provide a custom Configuration provider but that would cause issue in shared env like AppServers.

With JDK 1.6 the Configuration class now exposes a [ConfigurationSpi][config-java]. Its implementation is obtained via [Provider][provider-java] class to fetch the configuration. The Provider class is part of Java Security API and is used to provide plugability in Java Cryptography Architecture. This allows us to register a custom provider for configuration without affecting global settings. Also the SPI mechanism allows for programatic registration of custom provider.

>JAAS bundle would register a custom implementation of ConfigurationSpi and the client code would have to use the custom provider name to obtain that configuration and pass that on to LoginContext

All the changes done are present in following forks
* Felix - https://github.com/chetanmeh/felix/compare/jaas-osgi-adv
* Sling - https://github.com/chetanmeh/sling/compare/jaas-osgi-adv

##Felix JAAS Module
To enable this integration a new bundle [Apache Felix JAAS Support][felix-jaas] is added to Felix. This bundle provides following features

###LoginModule registration
The login modules can be registered via two mechanism

* OSGi Configuration
* LoginModuleFactory registered with the OSGi ServiceRegistry

####LoginModuleFactory
Any bundle which want to provide a LoginModule implementation would need to provide a factory service which implements the LoginModuleFactory interface

```Java
public interface LoginModuleFactory {

    String JAAS_CONTROL_FLAG = "jaas.controlFlag";
    String JAAS_REALM_NAME = "jaas.realmName";

    LoginModule createLoginModule();

}
```

In addition you can set following properties with the service registration
* jaas.controlFlag - LoginControlFlag to use like required, optional, requisite, sufficient. Default is set to required
* jaas.realmName - JAAS Realm name. If specified then LoginModule would be registered against given realm otherwise it is bound to a 'default' realm
* service.ranking - Ranking for the LoginModule. It would be used to order the various login modules

####OSGi Configuration
LoginModules can also be configured via configuration which is somewhat similar to the file based configuration

* Manifest Header Entry - The bundle would need to specify the LoginModule class it provides via *Jaas-ModuleClass* header.
* Create the required configuration through ConfigAdmin. You can add custom config via "Configuration" tab of Felix WebConsole

![JAAS Config](http://chetanmeh.github.com/images/jaas-config.png)

The configuration factory PID is `org.apache.felix.jaas.Configuration.factory`. Refer to the ui dialog in the Configuration UI for the property details

###Configuration SPI Settings
There are various ways in which LoginContext can be created depending on the usage mode. The JAAS support exposes following properties

![JAAS Config SPI](http://chetanmeh.github.com/images/jaas-spi-config.png)

* *Default JAAS Realm* - Name of the realm to use in case a LoginModule does not provide an explicit realmName. This is useful for single application mode where all LoginModule in an OSGi container are to be used. Usage of realm help in global settings because same config file is used to capture settings for all applications running on same JVM
* *JAAS Config Provider name* - Name against which the Configuration SPI provider should register
* *Configuration Policy* - This would be explained in next section


###Configuration Policy and Invocation Mode
Depending on the way we manage JAAS configuration via Configuration Policy setting the usage mode would wary

####Default
Under this mode the global JAAS configuration would not be touched so client code would need to fetch the Configuration and pass it explicitly

```java
import javax.security.auth.Subject;
import javax.security.auth.callback.CallbackHandler;
import javax.security.auth.login.Configuration;
import javax.security.auth.login.LoginContext;
import javax.security.auth.login.LoginException;
import javax.security.auth.spi.LoginModule;

Configuration config = Configuration.getInstance('JavaLoginConfig', //Algorithm name 
                           null, //Extra params to be passed. For this impl its null
                           'FelixJaasProvider' //Name of the config provider
                        );
```

Following points need to be considered this mode
* Client code needs to be aware of the name of the config provider. 
* Client bundle would need to have an import for package 'org.apache.felix.jaas.boot'. Refer to 'Boot classpath' section for more details
* Global configuration is not modified so other users of JAAS are not affected

####Replace Global Configuration
In this mode the JAAS bundle would replace the Global configuration through Configuration.setConfiguration call. In this mode the client code would use the normal LoginContext creation

```Java
    // let the LoginContext instantiate a new Subject
    LoginContext lc = new LoginContext("appName");
    lc.login();
```
Following points need to be considered this mode
* Client code is not aware of the provider name
* Client bundle would need to have an import for package 'org.apache.felix.jaas.boot'. Refer to 'Boot classpath' section for more details
* Global configuration is modified. So it might cause issue while running in co deployed scenarios like Application Server.

####Proxy Global Configuration
Similar to previous one  but it saves the default configuration and does a fallback check on that also. This should minimize any disruption in shared mode

###Boot classpath
Due to constraints in the JAAS specification, one class has to be available for all bundles. This class is called [ProxyLoginModule][ProxyLoginModule] and is a LoginModule that acts as a proxy for an OSGi defines LoginModule. If you plan to integrate this feature into another OSGi runtime, this class must be made available from the system classloader and the related package be part of the boot delegation classpath (or be deployed as a fragment attached to the system bundle).

This is similar to support provided in Karaf.

The other approach involves adding the import for `org.apache.felix.jaas.boot` package to the client bundle i.e. bundle which invokes LoginContext and then switch the Thread's Context Classloader (TCCL)

```java
final Thread current = Thread.currentThread();
final ClassLoader orig = current.getContextClassLoader();
try {
  current.setContextClassLoader(getClass().getClassLoader());
  loginContext = new LoginContext(appName, subject,callbackHandler, config);
} finally{
  current.setContextClassLoader(orig);
}
```
In this mode you need not  modify the boot classpath or fragment

###WebConsole Plugin
The bundle also provides a Felix WebConsole Plugin which provides details about the registered LoginModules. The details provided are also part of Configuration Status UI

![JAAS Config](http://chetanmeh.github.com/images/jaas-plugin.png)


###Implementation Details

The bundle registers an implementation of [ConfigurationSpi][config-java]. It then listens for LoginModuleFactory registrations and configuration events. For each such event it creates a LoginModuleProvider which are then used to determine the [AppConfigurationEntry](http://docs.oracle.com/javase/6/docs/api/javax/security/auth/login/AppConfigurationEntry.html).

The bundle also listens for Bundle start event and in that it checks for *Jaas-ModuleClass* header. If any such entry is found then that bundle is registered against the classname provided in that header entry. This information is later used to create the LoginModule instance

It also exposes a ProxyLoginModule class. This class needs to be imported by those bundle which perform JAAS authentication. This class acts a proxy for actual LoginModule. It is required as LoginContext still create the class via reflection

###Pending Items
* SecurityManager aware code - Current implementation does not take care of scenarios when SecurityManager is enabled
* Test Cases - Integration test cases have not be written (yet!!)

<a id="usage"></a>
##Usage
Follow the steps below to use the JAAS Support

###Build and deploy the bundle
You would need to build the JAAS module from git fork and deploy to your server

```
$ git clone https://github.com/chetanmeh/felix.git
$ cd felix
$ git checkout jaas-osgi-adv
$ cd jaas
$ mvn clean install
```
Deploy the bundle from install folder. If you are lazy download the bundle directly from [here](http://chetanmeh.github.com/binary/org.apache.felix.jaas-0.0.1-SNAPSHOT.jar)

###Import the package
This approach assumes we are using 'Default' configuration policy. So for this 

Add an import for 'org.apache.felix.jaas.boot' package in your bundle which would be creating LoginContext. 
```
<Import-Package>
...
org.apache.felix.jaas.boot
</Import-Package>
```

###Create LoginContext
Now you need to fetch the Congiuration and pass that to LoginContext

```java
import javax.security.auth.Subject;
import javax.security.auth.callback.CallbackHandler;
import javax.security.auth.login.Configuration;
import javax.security.auth.login.LoginContext;
import javax.security.auth.login.LoginException;
import javax.security.auth.spi.LoginModule;

Configuration config = Configuration.getInstance(
                          'JavaLoginConfig',   //Algorithm name 
                           null,               //Extra params to be passed. For this impl its null
                           'FelixJaasProvider' //Name of the config provider
                        );
LoginContext loginContext = new LoginContext(
                         'appName', //Name of the realm you want to use. 
                                    //Various LoginModule should be registered against 
                                    //this realm
                          subject,  //JAAS Subject
                          callbackHandler,  
                          config);
loginContext.login();
```

Also see [DelegatingLoginModule][DelegatingLoginModule] for usage of the same in Sling Jackrabbit Server bundle

###Deploy/Configure LoginModule
With client side ready you would need to deploy LoginModule. You have two options

1. Create LoginModule via LoginModuleFactory
2. Configure LoginModule via OSGi configuration

#### Configure LoginModule via OSGi configuration
This assumes you already have a LoginModule which is packaged as a bundle and just need to be configured to use. For this 

Step 1 - Add a *Jaas-ModuleClass* header in your Bundle configuration. This can be done via modifying the maven-bundle-plugin configuration

```
 <Jaas-ModuleClass>
org.apache.jackrabbit.core.security.authentication.DefaultLoginModule,
org.apache.jackrabbit.core.security.simple.SimpleLoginModule,
org.apache.sling.jcr.jackrabbit.server.security.SlingDefaultLoginModule
</Jaas-ModuleClass>
```

Step 2 - If you use Felix WebConsole then you can configure this LoginModule via going to http://localhost:8080/system/console/configMgr/org.apache.felix.jaas.Configuration.factory. In the configuration screen provide the required data and save it.

Step 3 - Check that you LoginModule is picked up through JAAS WebConsole plugin http://localhost:8080/system/console/jaas

That is it. Your LoginModule would be used in the next authentication call.

#### Create LoginModule via LoginModuleFactory
One example is present in [FormAuthenticationHandler][FormAuthenticationHandler]. Would try to provide a standalone example later

[karaf]:http://karaf.apache.org/manual/latest-2.2.x/developers-guide/security-framework.html
[JAAS]:http://docs.oracle.com/javase/6/docs/technotes/guides/security/jaas/JAASRefGuide.html
[stefan-pres]:http://www.slideshare.net/mfrancis/common-security-services-consolidation-patterns-for-legacy-components-stefan-vladov
[provider-java]:http://docs.oracle.com/javase/6/docs/api/java/security/Provider.html
[config-java]:http://docs.oracle.com/javase/6/docs/api/javax/security/auth/login/ConfigurationSpi.html
[felix-jaas]:https://github.com/chetanmeh/felix/tree/jaas-osgi-adv/jaas
[ProxyLoginModule]:https://github.com/chetanmeh/felix/blob/jaas-osgi-adv/jaas/src/main/java/org/apache/felix/jaas/boot/ProxyLoginModule.java
[DelegatingLoginModule]:https://github.com/chetanmeh/sling/blob/jaas-osgi-adv/bundles/jcr/jackrabbit-server/src/main/java/org/apache/sling/jcr/jackrabbit/server/impl/security/DelegatingLoginModule.java
[FormAuthenticationHandler]:https://github.com/chetanmeh/sling/blob/jaas-osgi-adv/bundles/auth/form/src/main/java/org/apache/sling/auth/form/impl/FormAuthenticationHandler.java