### Table creation methods

#### __sqlite__ 
###### _.sqlite()_

Tells Butterknife you want to create an in-memory sqlite database.

````
var bk = require('butterknife').sqlite()
````

#### __pgsql__ 
###### _.pgsql(dbConnectionString)_

Connects Butterknife to your PostgreSQL database, this is the default flavor of Butterknife, which can be changed through `config.json`.

If no arguments are passed to `.pgsql()`, or if the connection defaults to `pg://postgres:5432@localhost/` and can be configured through `config.json`. [Read more about database connections](#about-database-connections).

````
var bk = require('butterknife').pgsql('pg://mike:5432@localhost/butterknife')
````

#### __createTable__ _.createTable(dataobject, [tablename], [tableschema], [permanent])_

Syncronously creates a table in your PostgreSQL database. Optionally pass in a __tablename__ (default `bk`) or a __tableschema.__ By default, Butterknife will attempt to read the datatypes in your object. TODO Here's a list of supported datatypes and how they are mapped to SQL datatypes. By default, Butterknife will create a temporary table that exists only for this session. To instead create a permanent table, pass in `true` as boolean to __permanent__.

````
bk.createTable(data) // Creates a table, name defaulting to `bk`.
bk.createTable(data, 'cities') // Creates a table named `cities`.
bk.createTable(data, 'cities', 'name TEXT, temp NUMERIC[], country TEXT') // Creates a table named `cities` with this schema.
bk.createTable(data, 'cities', 'name TEXT, temp NUMERIC[], country TEXT', true) // Creates a permanent table named `cities` with this schema.

````

#### __createTableCommands__ 
###### _.createTableCommands(dataobject, [tablename], [tableschema], [permanent])_

Returns a json object with two keys `create` and `insert` that contain the sql commands to make the table from your data. This method does not actually create your table. Useful if you find datatypes or create and insert statements tedious. Used internally by `.createTable`.

````
var commands = createTableCommands(data)

console.log(commands)
/*
{ create: 'CREATE TEMP TABLE cities (uid INTEGER PRIMARY KEY,city TEXT,temp NUMERIC,country TEXT)',
  insert: 'INSERT INTO cities (city,temp,country) VALUES (\'New York\',27.2,\'USA\'),(\'Los A\'\'ngeles\',72,\'USA\'),(\'Paris\',34,\'F"rance\'),(\'Marseille\',43,\'F\'\'rance\'),(\'Lon"don\',33,\'UK\')' }*/
````

#### __createEmptyTable__ 
###### _.__createEmptyTable__(dataobject, [tablename], [tableschema], [permanent])_

Creates an empty table with the given data. Useful in conjunction with `insert` to make a table and then insert it with various data later.

__insert__ _.__insert__(dataobject, [tablename])_

Inserts a data object into an existing table.

##### Query methods

#### __query__ 
###### _.query(queryString, function)_

Queries the database and returns a json object with the query text and the resulting rows.

````
bk.query('SELECT * FROM cities LIMIT 2', function(result){
	console.log(result)
	/*
	{ query: 'SELECT * FROM cities LIMIT 2',
	  rows:
	   [ { uid: '1', city: 'New York', temp: [Object], country: 'USA' },
	     { uid: '2', city: 'Los Angeles', temp: [Object], country: 'USA' } 
     ] 
  }
  */
})
````

#### __query.each__ 
###### _.query.each(queryString, function)_

Same as `.query` except it returns the resulting rows one by one.

````
bk.query.each('SELECT * FROM cities LIMIT 2', function(row){
	console.log(row)
	/*
	{ uid: '1', city: 'New York', temp: [Object], country: 'USA' },
	{ uid: '2', city: 'Los Angeles', temp: [Object], country: 'USA' } 
  */
})
````

#### __queries__ 
###### _.queries(list, function)_

Takes a list of query strings, processes them synchronously and returns them in an array of objects. Each object has the same structure as the result object from `.query`

````
var queries = [
	'SELECT * FROM cities LIMIT 1',
	'SELECT * FROM cities LIMIT 1 OFFSET 1',
]
bk.queries(queries, function(result){
	console.log(result)
/*	[
  {
    "query": "SELECT * FROM cities LIMIT 1",
    "rows": [
      {
        "uid": "1",
        "city": "New York",
        "temp": [
          0,
          35
        ],
        "country": "USA"
      }
    ]
  },
  {
    "query": "SELECT * FROM cities LIMIT 1 OFFSET 1",
    "rows": [
      {
        "uid": "2",
        "city": "Los Angeles",
        "temp": [
          15,
          35
        ],
        "country": "USA"
      }
    ]
  }
]
*/
````

#### __queries.each__ 
###### _.queries.each(list, function)_

The same as `.queries` except the callback is invoked after each query is finished as opposed to waiting for them all to finish.