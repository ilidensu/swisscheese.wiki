Nodejs
 - Uses Callbacks for all functions instead of return as it is uses Asynchronous IO

Express
 - Model View Controller framework
 - Works like magic

React
 - frontend work precompied

MongoDB
 - NoSql database
 - based on schemas set up in the models

To add a admin/root user for mongodb

```
user admin
    db.CreateUser(
    {
        user: "siteUserAdmin",
        pwd: "password",
        roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
    }
)
```

change made to  

    nano /etc/mongod.conf 

to allow for authentication and over any connection

    bindIp: 127.0.0.1 // comment out this line
    #security: //uncomment this line
    authorization: 'enabled' //add this line to allow for authorization

save & and run 

    $ serivce mongo restart

Also Remember to open this port up in ufw

    $ sudo ufw allow 27017

Accessing mongodb from cmd line with auth

    $ mongo admin -u siteUserAdmin -p "userAdminAnyDatabase"


