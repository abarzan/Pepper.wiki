For installation and as an introduction tutorial I used a [Mongo DB Tutorial](https://www.tutorialspoint.com/mongodb/index.htm) on Tutorials Point.

* In the beginning make sure to add the _bin_ directory to the Path environment variable.
That way you can skip absolute paths when starting MongoDB server and client.
* When opening the connection to the database server, it will not start with a _test_ database as mentioned in the tutorial. Later in the instructions you will see how to create a database, which is quite simple: _use DATABASE-NAME_, which will create a database if one does not exist, otherwise it will connect to the existing database.
Update: the _test_ database apparently already exists by default in a MongoDB installation.