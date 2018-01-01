### Cruise JavaScript Plugin

The CruiseJS plugin runs a Java 8 Nashorn server side script engine. Commands sent to this plugin run on the server and return a JSON response. The Plugin provides access to the Cruise SessionObject and the Cruise Service object. 

````
{
    "parameters": {
        "name": "CruiseDirector",
        "id": "Generated"
    },
    "services": [
        {
            "parameters": {
                "pluginName": "CruiseDatabase",
                "action": "cDBCreatePool",
                "service": "CreatePoolService",
                "poolName": "MyPool",
                "config_DriverClassName": "org.mariadb.jdbc.Driver",
                "config_jdbcUrl": "jdbc:mysql://cruisesample.canimgkllxkw.us-west-2.rds.amazonaws.com/CruiseSample",
                "config_username": "stevechappell",
                "config_password": "Java#1111",
                "config_maximumPoolSize": "25",
                "config_minimumIdle": "5"
            }
        },
        {
            "parameters": {
                "pluginName": "CruiseJS",
                "action": "RunScript",
                "service": "scriptInsert",
                "Script": "var ser = cruSession.getService(\"insertCustomers\");\nfor(var i=0;i<2000;i++){ \n   ser.Parameter('CUSTOMERINDEX','XXXX1:000000000000'+i);\n   ser.Parameter('FIRSTNAME','FirstName'+i);\n   ser.Parameter('LASTNAME','LastNameName'+i);\n   print('XXXX1:000000000000'+i);\n   cruSession.goService(ser,true,true);\n}"
            }
        },
        {
            "parameters": {
                "execute": false,
                "pluginName": "CruiseDatabase",
                "action": "insert",
                "service": "insertCustomers",
                "poolName": "MyPool",
                "tableName": "CUSTOMER"
            }
        }
    ],
    "credentials": {
        "parameters": {
            "username": "admin",
            "password": "admin"
        }
    }
}
````
