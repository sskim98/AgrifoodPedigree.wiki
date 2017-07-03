## Tomcat settings

### Setting up tomcat-users.xml (for example, Tomcat admin ID:tomcatAdmin, Tomcat admin password:tomcatPasswd)
    <role rolename="manager-script"/>
    <role rolename="manager-gui"/>
    <role rolename="manager-jmx"/>
    <role rolename="manager-status"/>
    <user username="tomcatAdmin" password="adtomcatPasswdin" roles="manager-gui,manager-status"/>

### Setting up pms.war file
-------------------------------------
    systemLog:
      destination: file
      path: c:\mongodb\log\mongod.log
    storage:
      dbPath: c:\mongodb\data
    net:
      bindIp: 127.0.0.1
      port: 27117
--------------------------------------

### Configuring MongoDB authentication (for example, mongoDB admin ID:mongoDBAdmin, mongoDB admin password:mongoAdminPasswd)
    C:\Program Files\MongoDB\ ... \bin> mongo.exe 127.0.0.1:27117   
    > use admin   
    > db.createUser({user: "mongoDBAdmin", pwd:"mongoAdminPasswd", roles: ["userAdminAnyDatabase", "dbAdminAnyDatabase", "readWriteAnyDatabase"]})
    > exit
    C:\Program Files\MongoDB\ ... \bin>

### Enabling authentication option
Appending options to MongoDB configuration file like below:    

    security:    
      authorization: enabled    

### Connecting to database and creating user (for example, pedigree user id: testUser, pedigree user password: testPasswd)
    C:\Program Files\MongoDB\ ... \bin> mongo localhost:27117
    > use admin
    > db.auth("mongoDBAdmin", "mongoAdminPasswd")
    > use PedigreeSystem
    > db.createUser({user: "testUser", pwd: "testPasswd", roles: ["dbAdmin", "readWrite"]})
    > exit
    C:\Program Files\MongoDB\ ... \bin>

## Pedigree Management System settings

### Configuring DB name and account in war file
Decompress war file
edit WEB-INF\spring\appServlet\mongo-config.xml
   <mongo:mongo-client host="127.0.0.1" port="27117" credentials="testUser:testPasswd@PedigreeSystem">
Compress war file and locate the file into [tomcat-folder]/webapps

## Tomcat settings

### Pre-requisite
PKI certificate file and private key file, integrating the files into keystore.p12, locating the keystore file into [tomcat-folder]/keys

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

