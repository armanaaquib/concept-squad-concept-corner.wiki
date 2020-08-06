- #### Redundant Query strings

> We are using strings of query which results in problems like a missing semicolon, comma, and other syntactical errors of SQL. So we 
> need a query builder to make queries easily. We did spike on knex query builder, It resolves the problem but We have to find the 
> mechanism to test it.


- #### Redundant DataStore methods
> Many methods of DataStore have the same functionality except query and params. We need to find a way to extract common behaviors of 
> methods.

- #### Single route
> We have a single route for all handlers, which makes it hard to modify or add more handlers. So we need separate routes according to 
> actions.

- #### Some handlers have conditions
> We are doing different actions according to conditions in some handlers, We need to find a way to extract it from the handlers.

- #### Creating Modal popup using DOM 
> Popup for the delete confirmation is created and destroyed using vanilla javascript, which makes it difficult to add more attributes 
> to the modal popup. The better way of doing it is by creating mixin of modal and embed dynamic values into it. 

- #### Redundancy and inconsistency in CSS 
> We have a common grid system styling and buttons styling but few elements like boxes for question and answer should have same style 
> classes, But because of a minor change, the elements have different style classes which cause inconsistency. This can be avoided by 
> extraction of the common style used by the elements and override the necessary changes in their own CSS file.

- #### Creating session in handler-tests for every context:
> Few Context requires creating a mock session object, Every Context has a new session object which can be extracted in the describe 
> block and used in before each.

- #### File-based storage : 
>  We are using SQLite3 which is a file-based database. It is not persistent in the production environment. 
>    It can be resolved by using sever- client-based databases such as MySQL and PostgreSQL.   



     
 
