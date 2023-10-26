# Creating a Simple Film API in PHP

This Wiki contains a tutorial instructions to create the PHP files for building a set of simple API endpoints to serve film data in JSON format. We'll assume you have a web server environment with PHP and a MySQL database set up.

## Set Up Your Environment
1. Ensure you have a web server environment with PHP and MySQL installed.
2. Create a database and a table to store film data. For this tutorial, let's name the database "filmsdb" and the table "Films." The table should contain at least the following columns: `filmID`, `filmTitle`, `filmDescription`, `filmImage`, and `releaseDate`.
3. Edit the configuration file (e.g., `config.php`) to contain your database connection settings.
