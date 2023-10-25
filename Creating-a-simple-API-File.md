**Create the PHP API File**
1. Create a new PHP file in the folder `api/allData.php`).
2. Open `allData.php` in a code editor.

**Step 3: Write the PHP Code**
```php
<?php
// Include the configuration file to establish a database connection
require_once("config.php");

// Set the response header to specify JSON content
header('Content-Type: application/json; charset=utf-8');

// Define the SQL query to retrieve all films
$queryFilms = "SELECT * FROM Films";
$resultFilms = $mysqli->query($queryFilms);

// Initialize an array to store the results
$resultsArray = array();

// Fetch and format the database results as objects
while ($obj = $resultFilms->fetch_object()) {
    $resultsArray[] = $obj;
}

// Convert the results array to JSON
$json = json_encode($resultsArray);

// Send the JSON response to the client
echo $json;
?>
```

**Step 4: Save the File**
1. Save the `film-api.php` file in your web server's document root.

**Step 5: Test Your API**
1. Open a web browser and enter the URL for your API file, e.g., `http://localhost/film-api.php`.
2. You should see a JSON response containing film data, assuming your database table contains film records.

Congratulations, you've created a basic API in PHP to serve film data in JSON format. This API can be used to retrieve film information that can be consumed by various client applications. You can further enhance it by adding error handling and additional features as needed for your specific use case.