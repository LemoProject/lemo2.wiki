Bei der Datenbankanbindung ist darauf zu achten das die benötigten Treiber in der OSGi-Laufzeitumgebung als Bundles zur Verfügung stehen. 

1. Das benötigte jar-File bei Maven-Central runterladen.  
    <artifactId>mysql-connector-java</artifactId><version>5.1.35</version>
2. In den deploy-Ordner von Karaf kopieren. (Karaf erstellt daraufhin automatisch ein Bundle)
