## MongoDB settings
### Connecting to database
mongo localhost:(port)

### configuring administrator account
use admin
db.createUser( { user: "manager", pwd: "managerpassword", roles: ["userAdminAnyDatabase"] } )

### creating pedigree database and user account
use PedigreeSystem
db.createUser({user: "admin", pwd: "adminpassword", roles: [ "dbAdmin", "readWrite"]})

### creating windows service
mongod --install --serviceName MongoDB --serviceDisplayName MongoDB --dbpath C:\gsdev\db\data --logpath C:\gsdev\db\log\mongod.log

## Pedigree Management System settings
### Configuring DB name and account in war file
Decompress war file
edit WEB-INF\spring\appServlet\mongo-config.xml
   <mongo:mongo-client host="127.0.0.1" port="27117" credentials="admin:adminpassword@PedigreeSystem">
Compress war file and locate the file into [tomcat-folder]/webapps

## Tomcat settings
### Configuring DB name and account in war file
