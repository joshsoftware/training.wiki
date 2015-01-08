Now you have got a brief overview about MVC, so today we will dive into the details of model.

So if you want to design an application say like a blog application, what would be your approach ?? 
You would want some place to store data in a persistent way. Right ? So when we think of persistence, the first thing that comes into our mind is databases.

And when it is databases. Then you think about sql statements for creating database, creating/editing tables and adding data to it.

**ORM ?**
Object-Relational Mapping is a technique that connects the rich objects of an application to tables in a relational database management system. Using ORM, the properties and relationships of the objects in an application can be easily stored and retrieved from a database without writing SQL statements directly and with less overall database access code.

**ActiveRecord**
Rails gives us a ORM framework known as Active Record. 
Active Record gives us several mechanisms, the most important being the ability to:
* Represent models and their data.
* Represent associations between these models.
* Represent inheritance hierarchies through related models.
* Validate models before they get persisted to the database.
* Perform database operations in an object-oriented fashion

**Convention over Configuration**
### Naming Conventions

**Further reading**
[http://edgeguides.rubyonrails.org/active_record_basics.html](http://edgeguides.rubyonrails.org/active_record_basics.html)