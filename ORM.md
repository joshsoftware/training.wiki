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

* Naming Conventions
  * **Database Table** - Plural with underscores separating words (e.g. blog_authors).
  * **Model Class** - Singular with the first letter of each word capitalized (e.g. BlogAuthor).
  * **Foreign Key** - Follow the pattern singularized_table_name_id (e.g blog_author_id) 

**Creating Active Record Models**
Lets create a table first and add some data

`$ sqlite3 db/development.sqlite3`

 `sqlite> create table blogs(heading, content);`

 `sqlite> insert into blogs values('first article', 'lorem ipsum');`

 `sqlite> insert into blogs values('second article', 'lorem ipsum lorem ipsum');`

 `sqlite> select * from blogs;`

All you have to do is to subclass the ActiveRecord::Base class and you're good to go

```
class Blog < ActiveRecord::Base  
end
```

**CRUD: Reading and Writing Data**
Active Record automatically creates methods to allow an application to read and manipulate data stored within its tables.

**Challenges**
Overriding the Naming Conventions

**Further reading**
<http://edgeguides.rubyonrails.org/active_record_basics.html>