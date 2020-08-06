- #### Redundant Query strings
 We are using strings of query which results in problems like missing semicolon, comma and other syntactical error of SQL. So we need a query builder to make queries easily. We did spike on knex query builder, It resolves the problem but We have to find the mechanism to test it.

- #### Redundant DataStore methods
Many methods of DataStore have same functionality except query and params. We need to find a way to extract common behaviours of methods.

- #### Single route
We have a single route for all handlers, which makes hard to modify or add more handlers. So we need separate routes according to actions.

- #### Some handlers have conditions
We are doing different actions according to conditions in some handlers, We need to find a way to extract it from the handlers.