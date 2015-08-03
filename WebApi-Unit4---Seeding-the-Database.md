1. Describe how you display SQL queries in the debug console?

By adding  a constructor in BookService Context that includes the below mentioned line of code.
this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);

2. What method controls if related entities are loaded?
System.Data.Entity.Include extension method is used to load related entities in Eager Loading.  Within the class, Inqueryable function is used.

3.  What Columns are used to create relationships between tables?

Id in the Book Class and Id in the Author class are used to create relationship between the tables.

4.  How does Entity Framework map key relationships? What are the Model Object properties?
The key relationship is made by joining Book-Author relationship.  AuthorId, Name and Authors are the Model object properties.

5. What problems are caused by Circular References?
Circular References will create problems when serializing the models.  It will create circular object graph and throws error message/exception.




