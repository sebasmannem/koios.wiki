#General
[martinfowler.com](martinfowler.com/articles/microservices.html) shows some information about the background of microservices.
The way it is implemented in Koios, is:
* Every functionality is implemented in a different program, resulting in a different process
* Every functionality is connected by another microservice and/or connects to another microservice, with 2 important exceptions:
    * Connectors, which are connected by applications connecting to Koios
    * Adapters, which connect to data holders, such as structured databases
* Every Koios server is equiped with an agent, wich manages the services on the server
    * Starting new ones when necessary
    * Stopping unused services,
    * Reloading config of running microservices when neeed
    * Actionas like migrating (balancing load) and patching is done by stopping the victim and restarting them from new binaries, or on other servers

#List of microservices
##[[Connectors]]
These are the microservices that grant connectivity to the applications using Koios to gain acces to data.
Some examples are:
* [[psql-connector]]: a listener for psql clients (start with this, since it is open)
but more may be created later, like:
* [[ora-connector]]: a listener for Oracle client connections
* [[mssql-connector]]: a listener for SQL Server client connections
* [[mysql-connector]]: a listener for mySQL client connections
* [[nosql-connector]]: a listener for noSQL connections (most of them anyway), using REST

##[[Platform services]]
This is where the core of the koios platform lies.
All the logic and power comes from these services:
* [[platform-scan]]-service: collect data from (main) adapter(s). The complexity is in:
    * merge striped data
    * only proces one for synced data
    * skip data in backlogs
    * etc...
* [[platform-join]]-service: perform inner, outer, left and right join operations
* [[platform-group]]-service: perform grouping operations (might be a suboperation of scan and join aswel)
* [[platform-order]]-service: perform sorting operations
* [[platform-transaction]]-service: manage distributed transactions
* [[platform-constraint]]-service: check constraints

##[[Datamanagement services]]
* [[datamgmt-sync]]-service: sync data between multiple datasources
* [[datamgmt-migrate]]-service: migrate data from one data source to another

##[[Supporting services]]
* [[supporting-config]]-service: hold config for your cluster
* [[supporting-qep]]-service: generating Query Execution plan (connect the platform services together)
* [[supporting-auth]]-service: for federated authentication
* [[supporting-register]]-service: all microservices register themselves. This is input for management agents
* [[supporting-logging]]-service: all logging from all microservices are handled by logging services.

##[[Adapters]]
Some examples are:
* [[psql-adapter]]: an adapter that connects to psql clusters
but more may be created later, like:
* [[ora-adapter]]: an adapter that connects to oracle databases
* [[mssql-adapter]]: an adapter that connects to SQL Server instances
* [[mysql-adapter]]: an adapter that connects to mySQL databases
* [[nosql-adapter]]: an adapter that connects to noSQL databases (most of them anyway), using REST