Jackrabbit relies on [JAAS][JAAS] for performing user authentication. However using JAAS in OSGi environment is tricky because of classloading issues. Some effort has been done to enable usage of JAAS in OSGi. Refer to Jukka Zitting's [blog entry](http://blogs.adobe.com/jzitting/jaas-authentication-and-osgi/) for more details.

This document would describe a possible solution along with an implementation. It is based on the approach described by Stefan Vladov in the [presentation][stefan-pres] given by him at [OSGi Community Event 2011](http://www.osgi.org/CommunityEvent2011/HomePage)

### Features Supported
This solution supports following features
1. It can work both in standalone and AppServer deployments i.e. in those environment where global JAAS configuration might be used by other applications and our usage of JAAS should not affect them
2. It enables usage of OSGi Configuration support to dynamically configure the login modules.
3. It allows LoginModule instances to be created via factories registered in OSGi Service Registry
4. It does not require the client to depend on any OSGi API
5. It works well with the dynamic nature of the OSGi env

###High level approach
The basic problem with JAAS (in default form) is that it creates the LoginModule instance on its own. This poses problem in OSGi env as the client bundle does not have the visibility of all the required LoginModule classes.

A typical use of JAAS login looks like below

```Java
    // let the LoginContext instantiate a new Subject
    LoginContext lc = new LoginContext("entryFoo");
    lc.login();
```

In this mode the `LoginContext` would access the global JAAS `Configuration` internally via `Configuration.getConfiguration()`. In Sun JDK implementation The `Configuration` would then look for the a config file as defined via `java.security.auth.login.config` system property. This config is global and users are expected to add there own config as part of Relam in the config file. It was possible to priovide a custom Configuration provider but that would cause issue in shared env like AppServers. With JDK 1.6 the Configuration class now exposes a [ConfigurationSpi][config-java]. Its implemetation is obtained via [Provider][provider-java] class to fetch the configuration. The Provider class is part of Java Security API and is used to provide plugability in Java Cryptography Architecture. This allows us to register a custom provider for configuration without affecting global settings. Also the SPI mechanism allows for programatic registration of custom provider.

>So in brief we would register our own provider of Configuration and the client code would have to use the provider name to obtain that configuration and pass that on to LoginContext

###Sling JAAS Module
To enable this integration a new bundle is added  to Sling. This bundle provide following support

####LoginModule registration
The login modules can be registered via two mechanism

* OSGi Configuration
* LoginModuleFactory registered with the OSGi ServiceRegistry

#####LoginModuleFactory
Any bundle which want to provide a LoginModule implementation would need to provide a factory service which implements the LoginModuleFactory interface

```Java
public interface LoginModuleFactory {

    String JAAS_CONTROL_FLAG = "jaas.controlFlag";
    String JAAS_REALM_NAME = "jaas.realmName";

    LoginModule createLoginModule();

}
```

In addition you can set following properties with the service registration
* jaas.controlFlag - LoginControlFlag to use like required, optional, requsite, sufficient. Default is set to required
* jaas.realmName - JAAS Realm name. If specified then LoginModule would be registered against given realm otherwise it is bound to a 'default' realm
* service.ranking - Ranking for the LoginModule. It would be used to order the various login modules

#####OSGi Configuration
LoginModules can also be configured via configuration which is somewhat similar to the file based configuration

* Manifest Header Entry - The bundle would need to specify the LoginModule class it provides via *Jaas-ModuleClass* header.
* Create the required configuration through ConfigAdmin. You can custom config via "Configuration" tab of Felix WebConsole

![JAAS Config](http://chetanmeh.github.com/images/jaas-config.png)


# Provide an implementation for the [ConfigurationSpi][config-java]
# Registering of custom provider to expose the above SPI implementation


###Changes in Jackrabbit
To make use of the above JAAS module some changes would be required in way Jackrabbit performs authentication. Current JR fetches configuration via `Configuration.getConfiguration();` to fetch JAAS config and to see if any configuration is present for JR application. Instead of that it would have to use

```Java
Configuration.getInstance("JavaLoginConfig",null,jaasConfigProviderName)
```

Where
* JavaLoginConfig - It is the algorithm name defined for fetch JAAS configuration. Any provider willing to provide JAAS config would register a service for this algorithm.
* jaasConfigProviderName - Its the name of custom provider as defined by Sling JAAS Module to ensure that we do pick any other configuration

Following changes have been done
* Addition of a new attribute 'jaasConfigProviderName' in the Security element of the repository.xml
```xml
 <Security appName="Jackrabbit" jaasConfigProviderName="JavaLoginConfigOsgi">
        <SecurityManager class="org.apache.jackrabbit.core.DefaultSecurityManager" workspaceName="security">
        </SecurityManager>

        <AccessManager class="org.apache.sling.jcr.jackrabbit.server.impl.security.PluggableDefaultAccessManager">
        </AccessManager>

       <!-- <LoginModule class="org.apache.sling.jcr.jackrabbit.server.impl.security.PluggableDefaultLoginModule">
            <param name="anonymousId" value="anonymous"/>
            <param name="adminId" value="admin"/>
        </LoginModule>-->
    </Security>
```
* Modifying the JaasAuthContext to pass on the configuration explicitly to LoginContext

For complete details refer to [JAAS OSGi Fork][jr-fork]

###Changes in Sling


[JAAS]:http://docs.oracle.com/javase/6/docs/technotes/guides/security/jaas/JAASRefGuide.html
[stefan-pres]:http://www.slideshare.net/mfrancis/common-security-services-consolidation-patterns-for-legacy-components-stefan-vladov
[provider-java]:http://docs.oracle.com/javase/6/docs/api/java/security/Provider.html
[config-java]:http://docs.oracle.com/javase/6/docs/api/javax/security/auth/login/ConfigurationSpi.html
[jr-fork]:https://github.com/chetanmeh/jackrabbit/compare/jaas-osgi
