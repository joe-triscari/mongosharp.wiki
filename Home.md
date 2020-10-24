Welcome to the mongosharp wiki!

# Overview

MongoSharp is a homebrew query tool for MongoDB which I started back in 2016 during a particularly cold Wisconsin winter. At that time I had just begun utilizing MongoDB in some of my applications and as much as I enjoyed how it simplified my application development by eliminating the need for an ORM I was not enamored with the JSON based query syntax when it came to writing ad hoc queries against my collections. Luckily, at that time I was also interested in learning more about Microsoft's Roslyn project and was looking for a use case to try it out. From there I created a small proof of concept utility that dynamically executed ad hoc LINQ queries against my collections using the MongoDB C# driver. Naturally I desired auto completion, syntax highlighting and error detection when writing my LINQ queries so I added those features and little by little it grew from there. 

MongoSharp is not feature complete or bug free by any stretch of the imagination but I happily use it for all my querying needs. Admittedly, you could do a lot of the same querying in LINQPad which already has most of the dynamic code features I desire for MongoSharp. However, MongoSharp is OpenSource and dedicated to being a MongoDB query tool so I believe it has a lot of potential if others are interested in contributing to this project. 

Thanks for visiting and if you are interested in learning more check out the Getting Started page below:
[Getting Started](https://github.com/joe-triscari/mongosharp/wiki/Getting-Started)