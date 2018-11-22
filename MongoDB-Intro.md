# Tutorial

For installation and as an introduction tutorial I used a [Mongo DB Tutorial](https://www.tutorialspoint.com/mongodb/index.htm) on Tutorials Point.

* In the beginning make sure to add the _bin_ directory to the Path environment variable.
That way you can skip absolute paths when starting MongoDB server and client.
* When opening the connection to the database server, it will not start with a _test_ database as mentioned in the tutorial. Later in the instructions you will see how to create a database, which is quite simple: _use DATABASE-NAME_, which will create a database if one does not exist, otherwise it will connect to the existing database.<br>
**Update 1**: the _test_ database apparently already exists by default in a MongoDB installation.<br>
**Update 2**: it would seem that if you do not connect to any database you are by default connected to the test database.<br>

# Tips and Tricks

* If you are connected to the database and want to save a document(?) in a collection, you do not have to create the collection first. You can write _db.nameOfCollection.insert({"key":"value"})_ which will insert object/document in the newly created collection (if one does not already exist). To be noted that dash (-) cannot be used as a name of the collection (TODO check this).<br>
**Update 1**: it is possible that the collection is not created the way I describe above, or it's an implicit way of doing it, but there exists a command to create a collection, namely _db.createCollection()_<br>
**Update 2**: it would seem that I was correct and it is an implicit way of creating a collection; you can check the collections with _show collections_ (quite intuitive, good Mungos, good).<br>