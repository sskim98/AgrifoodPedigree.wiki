## MongoDB settings

### Running MongoDB
    C:\Program Files\MongoDB\ ... \bin> mongod.exe --dbpath C:\mongodb\data

### Running MongoDB as a windows service
    sc.exe create MongoDB_EPCIS binPath= "C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe --service --config=\"C:\epcisdb\mongod.cfg\"" DisplayName= "MongoDB_EPCIS" start= "auto"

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


