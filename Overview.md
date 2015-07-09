## INTRODUCTION
TODO

## TECHNOLOGIES
* Main
* * Java 7
* * OSGi Service Platform (Specification Version 5)
* * Apache Karaf 3 - https://karaf.apache.org/
* RESTful web services
* o JAX-RS
* o Jersey
* Persistence
* o JPA
* o Pax JPA (integrates JPA and OSGi)
* o Hibernate
* Web application
* o Jersey MVC
* o Freemarker Template Engine - - http://freemarker.org/
* Build/Deployment
*  Maven 3
* o Maven-Bundle-Plugin
* o Maven-iPojo-Plugin
* o Eclipse Lifecycle Integration
*  Apache Karaf
* o Apache Felix FileInstall
PROJECT STRUCTURE
PATH DESCRIPTION
/pom.xml Maven root project, all other projects inherit
properties and configuration from this one
/lemo-features.xml Karaf feature configuration, contains provisioning
information about required bundles
/de.lemo.tools.api API for registering learning analytics tools
/de.lemo.rest.api API for registering REST resources and static files
/de.lemo.rest.adapter Service Provider for the REST API
/de.lemo.tools.activitytime Activity Time example plugin
/de.lemo.tools.circlegraph Circle Graph example plugin
/de.lemo.webapp Web application for accessing analytics tools
/target/bundles Output directory for the bundles of all projects