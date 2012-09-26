Jackrabbit relies on [JAAS][JAAS] for performing user authentication. However using JAAS in OSGi environment is tricky because of classloading issues. Refer to [[Proposal for Jaas in OSGi|JAAS in OSGi]] for details around JAAS support. This document would focus on changes required in Jackrabbit and Sling to make use of that

##Changes in Jackrabbit
Refer to [mailing thread](http://markmail.org/thread/54vzxnwxsfk5apdv) for the discussion on the approach

###Approach A - Use explicit config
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

###Approach B - Use OSGi aware LoginModule
In this approach we would not modify JR code but instead have a LoginModule implementation which makes use of new JAAS support. Have a look at [DelegatingLoginModule][DelegatingLoginModule]. This LoginModule is configured via following repository.xml entry

```xml
 <Security appName="Jackrabbit">
        ...
        <LoginModule class="org.apache.sling.jcr.jackrabbit.server.impl.security.DelegatingLoginModule">
            <param name="anonymousId" value="anonymous"/>
            <param name="adminId" value="admin"/>
            <param name="delegateLoginModuleClass" value="org.apache.sling.jcr.jackrabbit.server.security.SlingDefaultLoginModule"/>
            <param name="appName" value="Jackrabbit"/>
            <param name="providerName" value="FelixJaasProvider"/>
        </LoginModule>
    </Security>
```
The DelegatingLoginModule would check for SPI based Configuration. If it is present it would use that and invoke LoginContext. Otherwise it would create an instance of `delegateLoginModuleClass` and use that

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
[DelegatingLoginModule]:https://github.com/chetanmeh/sling/blob/jaas-osgi-adv/bundles/jcr/jackrabbit-server/src/main/java/org/apache/sling/jcr/jackrabbit/server/impl/security/DelegatingLoginModule.java