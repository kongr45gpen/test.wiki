Database
===============






* Class name: Database
* Namespace: 





Properties
----------


### $dbc

```
private mixed $dbc
```





* Visibility: **private**


### $last_id

```
private mixed $last_id
```





* Visibility: **private**


Methods
-------


### \Database::__construct()

```
\MySQLi Database::\Database::__construct()()
```

Create a new connection to the database



* Visibility: **public**



### \Database::__destruct()

```
mixed Database::\Database::__destruct()()
```





* Visibility: **public**



### \Database::closeConnection()

```
\(void) Database::\Database::closeConnection()()
```

Close the current connection to the MySQL database



* Visibility: **public**



### \Database::isConnected()

```
\(void) Database::\Database::isConnected()()
```

Tests whether or not the connection to the database
is still active



* Visibility: **public**



### \Database::getInsertId()

```
integer Database::\Database::getInsertId()()
```

Get the unique row ID of the last row that was inserted



* Visibility: **public**



### \Database::query()

```
Array Database::\Database::query()(String $query, String $typeDef, Array $params)
```

Prepares and executes a MySQL prepared statement

<code>
     //the appropriate letters to show what type of variable will be passed
     //i - integer
     //d - double
     //s - string
     //b - blob

     $database = new Database(); //create a new database object

     $query = "SELECT * FROM table WHERE id = ?"; //write the prepared statement where ? are placeholders
     $params = array("1"); //all the parameters to be binded, in order
     $results = $database->query($query, "i", $params); //execute the prepared query
</code>

* Visibility: **public**

#### Arguments

* $query **String** - &lt;p&gt;The prepared SQL statement that will be executed&lt;/p&gt;
* $typeDef **String** - &lt;p&gt;The types of values that will be passed through the prepared statement&lt;/p&gt;
* $params **Array** - &lt;p&gt;The array of values that will be binded to the prepared statement&lt;/p&gt;


