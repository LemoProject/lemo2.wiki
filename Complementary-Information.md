### OSGI
TODO
### IPOJO
Component management frameworks handle the lifecycle of components and injection of services. There are
several component management frameworks for OSGi, for example Blueprint, Declarative Services, Felix
Dependency Manager and iPojo. All those frameworks can be used with Java annotations to automatically generate
component information at build time. At runtime, they all use the OSGi Service registry internally and therefore are
compatible with each other.
In Lemo, the iPojo framework and the maven-ipojo-plugin are used (but that is not a requirement, other
frameworks would work as well).
## ANNOTATIONS
### ANNOTATION LOCATION DETAILS
@Component Class Marks the class as container managed component (mandatory
annotation)
@Provides Class Marks the class an injectable service and defines implemented
service interfaces (by default all directly implemented
interfaces of the annotated class)
@Instantiate Class Instructs iPojo to create an instance of the component/service
@Requires Field Inject services into the annotated field (component won’t
start until all required services are available)
@Bind, @Unbind Method Inject services by calling bind/unbind method
@Validate,
@Invalidate Method Called when component starts/stops to initialize/cleanup the
component
To provide a service, three annotation need to be added to the class: @Component @Provides @Instantiate
To consume a service, only @Component is required.
Note: There a lot annotations named @Component in OSGi. Be careful to import the right one, from the
org.apache.felix.ipojo.annotations package.
### KARAF
Apache Karaf is OSGi runtime which supports features to ease development and distribution, including hot
deployment, dynamic configuration, logging and provisioning.
7LEMO 2.0 DEVELOPMENT GUIDE
CONSOLE
Karaf provides a console interface. The Karaf Console supports autocomplete with tab key. Commands can be
piped, e.g. you can use bundle:list | grep Lemo to get all lines containing the word “Lemo”. To quit Karaf,
you can use Ctrl+D.
There is also a web interface for Karaf available at http://localhost:8080/system/console/, which can be used to
conveniently list and manage bundles, to display the status of services and components, to display log entries or to
configure the application.
### DEBUGGING
Start Karaf with bin/karaf debug and attach a remote debugger to port 5555.
More information at https://karaf.apache.org/manual/latest-2.2.x/developers-guide/debugging.html
## LOGGING
### CONSOLE COMMAND INFO
log:tail Show automatically refreshing log, abort with Ctrl+C
(don’t use Ctrl+D in the log, it might crash)
log:exception-display Show last exception
log:set Set global log level
### TROUBLESHOOTING
If Karaf does not respond, restarting it can help.
When the Karaf installation is broken for unknown reasons (exceptions at startup, bundles behave weird etc.), you
can delete Karaf’s data/ directory as last resort. This will delete all cached bundles, log files, and any non-
persistent configuration. Start Karaf again and reinstall the Lemo feature (see section Quick Start).