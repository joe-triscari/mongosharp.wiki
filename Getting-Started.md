### Add a new connection

As with most query tools the first step is to add a new connection. 

![Add Connection](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Add-Connection.png)

1. In the Connection Browser pane click Add Connection and fill in all the relevant information
2. Test your connection then click Save.
3. Once your new connection is visible in the tree view you can expand to see all your collections.

### Specifying your schema for a collection

Before you can write a LINQ query you will need to associate a C# POCO model so that it is a strongly typed collection.

1. Right-click on your collection and choose Edit Model.
2. For simple models click the Auto Generate option. This will attempt to build the C# classes for you based on a sampling of the documents in your collection. 
3. Review the auto generated classes and make sure the correct any mistakes in the property types. MongoSharp cannot determine the type if all the fields in the same size were null. It may also have difficulty with nested objects and arrays. If the type cannot be determined it will use BsonValue which you should edit to the correct type. Also make any types nullable that should be.
4. Make sure the proper Root Class was defaulted for you or choose the correct one. If multiple classes are generate MongoSharp needs to know the root class of the document.
5. Validate your model code and click Save & Close.
6. At this point your collection icon should turn from red to blue. You are now ready to start writing LINQ queries.

![Edit Model](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Edit-Model.png)
![Auto Generate Model](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Auto-Gen-Model.png)
_The above collection was created using the [bios example collection](https://docs.mongodb.com/manual/reference/bios-example-collection/). The generated classes resulted in two errors that required manual correction. 1) The class name "award" had to be renamed to "awards". 2) The `_`id field needed to be changed from ObjectId to BsonValue because it contains both object ids and integer values._

**Note**: For complex queries you have the option to copy & paste your model code directly into the editor.

**Note**: MongoSharp does have support for executing JSON queries in which case a model is not required. The result will always be a BsonDocument.

### Writing your first query

