1. Checkout the lemo git repository use LemoProject/lemo2 with branch: develop 

2. Download the binary distribution of Apache Karaf 3 for your operating system (https://karaf.apache.org/index/community/download.html#Karaf3.0.4), unpack the downloaded archive. (Take the latest 3.x.x Version or search for the 3.0.4 Version)

3. Copy the lemo-features.xml file into the Karaf deploy/ directory

4. Create a new file named org.apache.felix.fileinstall-lemo.cfg in the Karaf deploy/ directory, with the following contents (replace <workspace> with the actual path to where the project is).  
felix.fileinstall.dir = <workspace>/lemo/target/bundles  
felix.fileinstall.poll = 100  
This will check the Maven output directory for changes ever 100ms and update the bundles. Only slashes (/) are supported for path, even on Windows.

5. Start Karaf with command bin/karaf or bin/karaf.bat 

6. In the Karaf console, install the lemo features with the following command:  
feature:install lemo-develop

6. Open the browser and go to http://localhost:8080/ to open the web application