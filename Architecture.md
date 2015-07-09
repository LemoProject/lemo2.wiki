## APIS
### REST API
The REST API defines a mechanism to register REST resources and static file mapping for any bundle.
Any service implementing de.lemo.rest.api.WebResource and containing a valid @javax.ws.rs.Path
annotation, will be registered as a REST resource in the global Jersey REST application.
Any static resources in the /assets/ directory of the bundle are made accessible at the path /lemo/<web-
resource-path>/assets
Note: The registered resource will be handled as singleton by Jersey, as if it were annotated with
@javax.inject.Singleton – Some types of injection described in Jersey’s documentation might not work.
### TOOL API
The Tool API is used to define LA Tool services. LA tools are highly decoupled from the rest of the application, so
the API’s interfaces do not contain any methods. Instead, only meta-data about the tools is provided (e.g. name
and description of the tool and paths to script or image files). Other components can then access the tool’s meta-
data and for example display those information to the user (like the Webapp Plugin does).
Any service implementing de.lemo.tools.api.AnalyticsTool will be registered as an analytics tool. The
meta-data is provided as OSGi Service properties.
### COMMON PROPERTIES
TODO
Note: A service can both implement WebResource and AnalyticsTool at the same time.
### PERSISTENCE
JPA is integrated in OSGi by Apache Aries 1 . The basic approach to
1.
2.
3.
4.
5.
Provide a data source
Provide a persistence unit (PU): persistence.xml + JPA entity classes
Create and register EntityManagerFactory (EMF) service in the PU bundle
Inject EMF into consumers, use it to create an EntityManager (EM)
Use EM to access the database
### DATASOURCES
Based on https://ops4j1.jira.com/wiki/display/PAXJDBC/Create+DataSource+from+config
### PERSISTENCE PROVIDER
de.lemo.persistence.provider.lemo – contains example H2 file database for lemo configuration (user data, settings)
de.lemo.persistence.provider.gdmla – NOT YET WORKING – contains gdmla persistence unit (mining data)

http://aries.apache.org/modules/jpaproject.html

### SECURITY
Not yet implemented
### WEBAPP
The Webapp plugin provides a web frontend for all learning analytics tools. Each tool gets its own URL and web
page. The web app uses tool meta-data to include names, URLs or scripts of the tools in HTML pages.

The web application is registered at the root path (/)
Jersey and Jersey MVC are used for routing
Freemarker is used as template engine
Note: The Webapp plugin registers its own servlet with the OSGi HTTP Service and does not use the Lemo REST API.