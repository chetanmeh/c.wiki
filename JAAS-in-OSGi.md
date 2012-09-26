Using JAAS in OSGi environment is tricky because of classloading issues. Some effort has been done to enable usage of JAAS in OSGi. 

1. [JAAS support in Apache Karaf][karaf]
2. Proposal by Stefan Vladov in the [presentation][stefan-pres] given by him at [OSGi Community Event 2011](http://www.osgi.org/CommunityEvent2011/HomePage). 

Refer to Jukka Zitting's [blog entry](http://blogs.adobe.com/jzitting/jaas-authentication-and-osgi/) for more details.

This document would describe a possible solution along with an implementation. It is primarily based on second approach and borrows some features from Karaf implementation.  This POC is done to enable better integration of Jackrabbit authentication logic in Sling based OSGi env. The core JAAS support however has no dependency on Sling or Jackrabbit and can be used in other OSGi env

## Features Supported
This solution supports following features

1. It can work both in Standalone and AppServer deployments i.e. in those environment where global JAAS configuration might be used by other applications and our usage of JAAS should not affect them
2. It enables usage of OSGi Configuration support to dynamically configure the login modules.
3. It allows LoginModule instances to be created via factories registered in OSGi Service Registry
4. It does not require the client to depend on any OSGi API
5. It works well with the dynamic nature of the OSGi env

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

###Invocation Modes
There are various ways in which LoginContext can be created depending on the usage mode. The JAAS support exposes following properties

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


[karaf]:http://karaf.apache.org/manual/latest-2.2.x/developers-guide/security-framework.html
[JAAS]:http://docs.oracle.com/javase/6/docs/technotes/guides/security/jaas/JAASRefGuide.html
[stefan-pres]:http://www.slideshare.net/mfrancis/common-security-services-consolidation-patterns-for-legacy-components-stefan-vladov
[provider-java]:http://docs.oracle.com/javase/6/docs/api/java/security/Provider.html
[config-java]:http://docs.oracle.com/javase/6/docs/api/javax/security/auth/login/ConfigurationSpi.html
[felix-jaas]:https://github.com/chetanmeh/felix/tree/jaas-osgi-adv/jaas