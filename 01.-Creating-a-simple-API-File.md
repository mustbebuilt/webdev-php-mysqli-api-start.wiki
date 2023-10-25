**Create the PHP API File**

Create a new PHP file `api/allData.php` to provide all the film data in JSON format.

**Write the PHP Code**

Include the `config.php` file, which is used to set up the database connection. This file typically contains important information such as the database server hostname, username, password, and database name. By including this file, we can establish a connection to the database, which is essential for retrieving film data.

```php
<?php
// Include the configuration file to establish a database connection
require_once("config.php");
```
**Add the HTTP response header to inform the client that the content being returned is in JSON format. This header ensures that the client knows how to interpret the data it receives. We also specify the character encoding as UTF-8 to handle international characters properly.

```php
// Set the response header to specify JSON content
header('Content-Type: application/json; charset=utf-8');
```
Construct an SQL query to select all records from the "Films" table. The query retrieves all columns from each row in the table. After defining the query, we use the `$mysqli->query()` method to execute it. The result is stored in the `$resultFilms` variable, which will contain the data retrieved from the database.

```php
// Define the SQL query to retrieve all films
$queryFilms = "SELECT * FROM Films";
$resultFilms = $mysqli->query($queryFilms);
```
Create an empty array called `$resultsArray`. This array will be used to collect the film data as we fetch it from the database.

```php
// Initialize an array to store the results
$resultsArray = array();
```
Use a `while` loop to iterate through the result set obtained from the database query. For each row in the result set, we fetch an object using the `$resultFilms->fetch_object()` method. This object represents a film record.

The fetched objects are then appended to the `$resultsArray`. This loop effectively formats the database results as an array of objects, making it easier to work with the data.


```php
// Fetch and format the database results as objects
while ($obj = $resultFilms->fetch_object()) {
    $resultsArray[] = $obj;
}
```

Once all the film data is collected in the `$resultsArray`, use the `json_encode()` function to convert this array into a JSON representation. JSON is a lightweight data interchange format that is easy for applications to read and parse.


```php
// Convert the results array to JSON
$json = json_encode($resultsArray);
```
Finally, use `echo` to send the JSON data as the response to the client that made the request. The client can now receive and parse this JSON data, making it available for display or further processing in their application.

```php
// Send the JSON response to the client
echo $json;
?>
```

In summary, this section of code performs several important tasks: it establishes a database connection, constructs an SQL query, retrieves data from the database, formats that data into a JSON-ready array, converts the array to JSON, and sends the JSON response to the client. This code serves as the core logic for creating a simple API to provide film data in JSON format.