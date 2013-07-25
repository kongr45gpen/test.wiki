===============

### Properties
----------



### Methods
----------

#### __construct

<code>
[MySQLi](http://php.net/manual/en/class.mysqli.php) __construct()
</code>

Create a new connection to the database

#### __destruct

<code>
 __destruct()
</code>



#### closeConnection

<code>
[(void)](http://php.net/manual/en/class.(void).php) closeConnection()
</code>

Close the current connection to the MySQL database

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td></td><td>[(void)](http://php.net/manual/en/class.(void).php)</td><td></td></tr></table>

#### isConnected

<code>
[(void)](http://php.net/manual/en/class.(void).php) isConnected()
</code>

Tests whether or not the connection to the database
is still active

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td></td><td>[(void)](http://php.net/manual/en/class.(void).php)</td><td></td></tr></table>

#### getInsertId

<code>
[integer](http://php.net/manual/en/class.integer.php) getInsertId()
</code>

Get the unique row ID of the last row that was inserted

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td></td><td>[(void)](http://php.net/manual/en/class.(void).php)</td><td></td></tr></table>

#### query

<code>
[Array](http://php.net/manual/en/class.array.php) query($query, $typeDef, $params)
</code>

Prepares and executes a MySQL prepared statement

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$query</td><td>[String](http://php.net/manual/en/class.string.php)</td><td>The prepared SQL statement that will be executed</td></tr><tr><td>$typeDef</td><td>[String](http://php.net/manual/en/class.string.php)</td><td>The types of values that will be passed through the prepared statement</td></tr><tr><td>$params</td><td>[Array](http://php.net/manual/en/class.array.php)</td><td>The array of values that will be binded to the prepared statement</td></tr></table>

