# Add a new connection

As with most query tools the first step is to add a new connection. 

![Add Connection](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Add-Connection.png)

1. In the Connection Browser pane click **Add Connection** and fill in all the relevant information
2. **Test** your connection then click **Save**.
3. Once your new connection is added to the tree view you can expand it to see all your collections.

# Specifying the schema for a collection

Before you can write a LINQ query you will need to associate a C# POCO model to your collection so that it is strongly typed.

1. Right-click on your collection and choose **Edit Model**.
2. For simple models click the **Auto Generate** option. This will attempt to generate the C# classes for you based on a sampling of the documents in your collection. 
3. Review the auto generated classes and make sure to correct any mistakes with the property types. MongoSharp cannot determine the type if all the fields in the sample were null. It may also have difficulty with nested objects and arrays. If the type cannot be determined it will default to BsonValue which you should then change to the correct type. Also make any types nullable that may contain null values.
4. Make sure the proper Root Class was defaulted for you or choose the correct one. If multiple classes are generated MongoSharp needs to know the root class of the document.
5. Validate your model code and click **Save & Close**.
6. At this point your collection icon should turn from red to blue. You are now ready to start writing LINQ queries.

![Edit Model](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Edit-Model.png)
![Auto Generate Model](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Auto-Gen-Model.png)
_The above collection was created using the [bios example collection](https://docs.mongodb.com/manual/reference/bios-example-collection/). Running a query using the default generated classes results in a error that must be manually fixed. The `_`id field needed to be changed from ObjectId to BsonValue because it contains both object ids and integer values._

**Note**: For complex queries you have the option to copy & paste your model code directly into the editor.

**Note**: MongoSharp does have support for executing JSON queries in which case a model is not required. The result will always be a BsonDocument.

# Writing your first query

The simplest way to open a new editor is to drag and drop from the collection icon to the editor area.

![Drag & Drop Open Editor](https://github.com/joe-triscari/mongosharp/blob/master/help/img/Open-editor-drag-drop.gif)

You can now execute the default query which will dump the first 200 documents from the collection.

## Results View

After your query successfully executes you can view the results in a table view, tree view and JSON view. The table view is the default but this can be changed in the Preferences.

## Mode

By default the editor will be in **C# Query** mode which allows you to focus on writing a single LINQ query. MongoSharp will handle executing this query and dumping out the results.

You have the full power of C# at your disposal so you can switch to **C# Statements** mode and start writing more complex C# code. In this mode you pass results to the Dump() method to view them in a Results tab. You can also call Dump multiple times which will create multiple Results tabs.

![Statements Mode](https://github.com/joe-triscari/mongosharp/blob/master/help/img/statement-mode.png)

# Additional Features

### Code Snippets

More to come...