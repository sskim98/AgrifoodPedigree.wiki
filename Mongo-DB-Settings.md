## MongoDB settings

### Running MongoDB
C:\Program Files\MongoDB\ ... \mongod.exe --dbpath C:\mongodb\data

### Running MongoDB as a windows service
C:\Program Files\MongoDB\ ... \mongod.exe -f C:\mongodb\mongod.cfg -install

### Setting up MongoDB configuration file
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

### Configuring MongoDB authentication
    > C:\Program Files\MongoDB\ ... \mongo.exe 127.0.0.1:(port)   
    > use admin   
    > db.createUser({user: "(managername)", pwd:"(managerpwd)", roles: ["userAdminAnyDatabase", "dbAdminAnyDatabase", "readWriteAnyDatabase"]})
    > exit

### Enabling authentication option
Appending options to MongoDB configuration file like below:    

        security:    
          authorization: enabled    

### Connecting to database and creating user
    > mongo localhost:(port)
    > use admin
    > db.auth("(managername)", "(managerpwd)")
    > use PedigreeSystem
    > db.createUser({user: "(username)", pwd: "(userpwd)", roles: ["dbAdmin", "readWrite"]})
    > exit

### configuring administrator account
    > use admin
    > db.createUser( { user: "manager", pwd: "managerpassword", roles: ["userAdminAnyDatabase"] } )

### creating pedigree database and user account
    > use PedigreeSystem
    > db.createUser({user: "admin", pwd: "adminpassword", roles: [ "dbAdmin", "readWrite"]})

### creating windows service
    > mongod --install --serviceName MongoDB --serviceDisplayName MongoDB --dbpath C:\gsdev\db\data --logpath C:\gsdev\db\log\mongod.log


## Pedigree Management System settings

### Configuring DB name and account in war file
Decompress war file
edit WEB-INF\spring\appServlet\mongo-config.xml
   <mongo:mongo-client host="127.0.0.1" port="27117" credentials="(username):(userpwd)@PedigreeSystem">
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

