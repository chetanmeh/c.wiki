Jackrabbit relies on [JAAS][JAAS] for performing user authentication. However using JAAS in OSGi environment is tricky because of classloading issues. Some effort has been done to enable usage of JAAS in OSGi. Refer to Jukka Zitting's [blog entry](http://blogs.adobe.com/jzitting/jaas-authentication-and-osgi/) for more details.

This document would describe a possible solution along with an implementation. It is based on the approach described by Stefan Vladov in the [presentation][stefan-pres] given by him at [OSGi Community Event 2011](http://www.osgi.org/CommunityEvent2011/HomePage). This POC is done to enable better integration of Jackrabbit authentication logic in Sling based OSGi env. The core JAAS support however has no dependency on Sling or Jackrabbit and can be used in other OSGi env

## Features Supported
This solution supports following features

1. It can work both in standalone and AppServer deployments i.e. in those environment where global JAAS configuration might be used by other applications and our usage of JAAS should not affect them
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

With JDK 1.6 the Configuration class now exposes a [ConfigurationSpi][config-java]. Its implemetation is obtained via [Provider][provider-java] class to fetch the configuration. The Provider class is part of Java Security API and is used to provide plugability in Java Cryptography Architecture. This allows us to register a custom provider for configuration without affecting global settings. Also the SPI mechanism allows for programatic registration of custom provider.

>So in brief we would register a custom implementation of ConfigurationSpi and the client code would have to use the custom provider name to obtain that configuration and pass that on to LoginContext

All the changes done are present in following forks
* Jackrabbit - https://github.com/chetanmeh/jackrabbit/compare/jaas-osgi
* Sling - https://github.com/chetanmeh/sling/compare/jaas-osgi

##Sling JAAS Module
To enable this integration a new bundle [Apache Sling JAAS Support](https://github.com/chetanmeh/sling/tree/jaas-osgi/bundles/auth/jaas) is added  to Sling. This bundle provides following fetures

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

The configuration factory PID is `org.apache.sling.auth.jaas.Configuration`. Refer to the ui dialog in the Configuration UI for the property details


###WebConsole Plugin
The bundle also provides a Felix WebConsole Plugin which provides details about the registered LoginModules. The details provided are also part of Configuration Status UI

![JAAS Config](http://chetanmeh.github.com/images/jaas-plugin.png)


###Implementation Details

The bundle registers an implementation of [ConfigurationSpi][config-java]. It then listens for LoginModuleFactory registrations and configuration events. For each such event it creates a LoginModuleProvider which are then used to determine the [AppConfigurationEntry](http://docs.oracle.com/javase/6/docs/api/javax/security/auth/login/AppConfigurationEntry.html).

The bundle also listens for Bundle start event and in that it checks for *Jaas-ModuleClass* header. If any such entry is found then that bundle is registered against the classname provided in that header entry. This information is later used to create the LoginModule instance

It also exposes a ProxyLoginModule class. This class needs to be imported by those bundle which perform JAAS authentication. This class acts a proxy for actual LoginModule. It is required as LoginContext still create the class via reflection


##Changes in Jackrabbit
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

For complete details refer to [JAAS OSGi Fork][jr-fork]. Also there are some open items mentioned in the end which might require some more changes in JAckrabbit

##Changes in Sling

Apart from addition of new JAAS module couple of more changes were required to get JAAS based authentication work in Sling. By default Sling uses its own abstraction over JAAS login in the form of [LoginModulePlugin](http://sling.apache.org/apidocs/sling5/org/apache/sling/jcr/jackrabbit/server/security/LoginModulePlugin.html). It registers a `PluggableDefaultLoginModule` which internally multiplexes the calls with various LoginModulePlugin implementations registered with the OSGi SR. So to get it working with JAAS change were done in following components

###Jackrabbit Server bundle

####Package Import Export
Following extra packages were exported
* org.apache.jackrabbit.core.security.principal;version=2.2.5,
* org.apache.jackrabbit.core.security.authentication;version=2.2.5,
* org.apache.jackrabbit.core.security.authentication.token;version=2.2.5

Also an import was made for `org.apache.sling.auth.jaas` so that `ProxyLoginModule` can be created by LoginContext. It also registers couple of class as part of 'Jaas-ModuleClass' header

####SlingDefaultLoginModule
To get the existing LoginModuleLogin work easily with the JAAS based logic a new LoginModule is added `SlingDefaultLoginModule`. This module implements most of the logic which is currently present in the `PluggableDefaultLoginModule`. So to port existing LoginModulePlugin to JAAS approach the loginmodule must extend the 'SlingDefaultLoginModule and override approapriate method. For an example see the FormLoginModule (explained later in the doc)

####Repository Configuration
A new attribute `jaasConfigProviderName` was added to the Security element. Also the LoginModule entry is removed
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

#### Repository Startup Ordering

To be explained ...

### Form Authentication
The Form authentication logic currently registers a FormLoginModulePlugin. That logic is ported to `FormLoginModule` class which extends the `SlingDefaultLoginModule`. The FormAuthenticationHandler implement the LoginModuleFactory interface and it creates new instance of FormLoginModule

###PrincipalProviderRegistry Support
A LoginModule typically requires a custom [PrincipalProvider][PrincipalProvider]. This bundle provides an implementation for the [PrincipalProviderRegistry][PrincipalProviderRegistry] which uses whiteboard pattern to register custom PrincipalProviders

##Open Items
Following are some of the items which would require more inputs from the team

### A-Packages to export
Performing a dependency analysis of the some of the existing LoginModule shows following dependencies

1. org.apache.jackrabbit.core
    * org.apache.jackrabbit.core.SessionImpl.createSession(workSpace Name)
2. org.apache.jackrabbit.core.security
    * org.apache.jackrabbit.core.security.UserPrincipal
3. org.apache.jackrabbit.core.security.authentication
    * org.apache.jackrabbit.core.security.authentication.AbstractLoginModule;
    * org.apache.jackrabbit.core.security.authentication.Authentication;
    * org.apache.jackrabbit.core.security.authentication.RepositoryCallback;
4. org.apache.jackrabbit.core.security.authentication.token
    * org.apache.jackrabbit.core.security.authentication.token.TokenBasedAuthentication
5. org.apache.jackrabbit.core.security.principal
    * org.apache.jackrabbit.core.security.principal.AbstractPrincipalProvider
    * org.apache.jackrabbit.core.security.principal.PrincipalIteratorAdapter
    * org.apache.jackrabbit.core.security.principal.PrincipalImpl
    * org.apache.jackrabbit.core.security.principal.PrincipalProvider
    * org.apache.jackrabbit.core.security.principal.PrincipalProviderRegistry

To get a LoginModule work in OSGi env we would need to expose these packages as part of Export-Package instruction. As a package is part of public API we would need to be careful here. Of the 5 above last 3 are required as they contain the required API classes (AbstractLoginModule,PrincipalProvider,TokenAuthenticationHandler) etc.

However the first one is problamatic as it exposes the core API package.

>So we would need a way to expose the SessionImpl.createSession(workSpace Name) without exposing the `org.apache.jackrabbit.core` package

###B-Managing PrincipalProviderRegistry
Currently the PrincipalProvider instances are created via reflection. This poses problem in OSGi env. To address this we would need a way to have PrincipalProviderRegistry exposed to OSGi. One possible approach (wip) is to extend the DefaultLoginModule and provide a proxy PrincipalProviderRegistry

###C-Managing Repository Startup Order
Currently the way repository is started it does not have a direct dependency on JAAS subsystem. So far this does not posed a problem because JAAS logic was dependent on OSGi dynamics. However with requirement of OSGi based ConfigurationSpi it is possible that Repository starts before the ConfigurationSpi is ready

[JAAS]:http://docs.oracle.com/javase/6/docs/technotes/guides/security/jaas/JAASRefGuide.html
[stefan-pres]:http://www.slideshare.net/mfrancis/common-security-services-consolidation-patterns-for-legacy-components-stefan-vladov
[provider-java]:http://docs.oracle.com/javase/6/docs/api/java/security/Provider.html
[config-java]:http://docs.oracle.com/javase/6/docs/api/javax/security/auth/login/ConfigurationSpi.html
[jr-fork]:https://github.com/chetanmeh/jackrabbit/compare/jaas-osgi
[PrincipalProvider]:http://jackrabbit.apache.org/api/2.1/org/apache/jackrabbit/core/security/principal/PrincipalProvider.html
[PrincipalProviderRegistry]:http://jackrabbit.apache.org/api/2.1/org/apache/jackrabbit/core/security/principal/PrincipalProviderRegistry.html
