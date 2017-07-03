## Tomcat settings

### Pre-requisite
* pms.war file 
* PKI certificate file and private key file, integrating the files into keystore.p12, locating the keystore file into [tomcat-folder]/keys

### Setting up tomcat-users.xml (for example, Tomcat admin ID:tomcatAdmin, Tomcat admin password:tomcatPasswd)
    <role rolename="manager-script"/>
    <role rolename="manager-gui"/>
    <role rolename="manager-jmx"/>
    <role rolename="manager-status"/>
    <user username="tomcatAdmin" password="adtomcatPasswdin" roles="manager-gui,manager-status"/>

### Configuring [tomcat-folder]/conf/server.xml

    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />

    <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="want" sslProtocol="TLS"
               keystoreFile="${catalina.home}/keys/keystore.p12" 
               keystorePass="password"
               keystoreType="pkcs12"
               acceptAnyCert="true"
               />

### Setting up pms.war file
* connecting to http://localhost:(tomcat service port)/manager/html
* Typing tomcat admin ID and password
* Uploading pms.war file

### Configuring DB name and account in war file (for example, PMS admin ID:pmsAdmin, PMS admin password:pmsPasswd)
edit webapps\pms\WEB-INF\spring\appServlet\mongo-config.xml
   <mongo:mongo-client host="127.0.0.1" port="27117" credentials="pmsAdmin:pmsPasswd@PedigreeSystem">
Compress war file and locate the file into [tomcat-folder]/webapps



