Welcome to the mongosharp wiki!

# Overview

MongoSharp is a homebrew query tool for MongoDB which I started back in 2016 during a particularly cold Wisconsin winter. At that time I had just begun utilizing MongoDB in some of my applications and as much as I enjoyed how it simplified my application development but eliminating the need for an ORM I was not enamored with the JSON based query syntax when it came to writing adhoc queries against my collections. Luckily, at that time I was also interested in learning more about Microsoft's Roslyn project and was looking a use case to try it out. From there I created a small proof of concept utility that dynamically executed adhoc LINQ queries against my collections using the MongoDB C# driver. 