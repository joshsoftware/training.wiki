So now we know how to create a table in SQLlite, and access it from the rails console. We can even add, edit, delete rows from tables using the console. But what if the client comes in and says that he wants to move the database to MySQL or maybe Postgres. What then ??

Migrations to the rescue !! 

**Migration Overview**
Migrations are a convenient way to alter your database schema over time in a consistent and easy way. They use a Ruby DSL so that you don't have to write SQL by hand, allowing your schema and changes to be database independent.

**Creating a migration**
Here's an example of a migration:

```
class CreateProducts < ActiveRecord::Migration  
  def change  
    create_table :products do |t|  
      t.string :name  
      t.text :description  
 
      t.timestamps null: false  
    end  
  end  
end
```
This migration adds a table called products with a string column called name and a text column called description. A primary key column called id will also be added implicitly, as it's the default primary key for all Active Record models. The timestamps macro adds two columns, created_at and updated_at. These special columns are automatically managed by Active Record if they exist.

**Reversing migrations**
Note that we define the change that we want to happen moving forward in time. Before this migration is run, there will be no table. After, the table will exist. Active Record knows how to reverse this migration as well: if we roll this migration back, it will remove the table.

On databases that support transactions with statements that change the schema, migrations are wrapped in a transaction. If the database does not support this then when a migration fails the parts of it that succeeded will not be rolled back. You will have to rollback the changes that were made by hand.

```
class ChangeProductsPrice < ActiveRecord::Migration
  def up
    change_table :products do |t|
      t.change :price, :string
    end
  end
 
  def down
    change_table :products do |t|
      t.change :price, :integer
    end
  end
end
```

**Further examples**

Type in 
`rails generate migration AddPartNumberToProducts`
This will create an empty but appropriately named migration:
```
class AddPartNumberToProducts < ActiveRecord::Migration
  def change
  end
end
```

If the migration name is of the form "AddXXXToYYY" or "RemoveXXXFromYYY" and is followed by a list of column names and types then a migration containing the appropriate add_column and remove_column statements will be created.

`$ bin/rails generate migration AddPartNumberToProducts part_number:string`
will generate

```
class AddPartNumberToProducts < ActiveRecord::Migration
  def change
    add_column :products, :part_number, :string
  end
end
```

If you'd like to add an index on the new column, you can do that as well:

```
$ bin/rails generate migration AddPartNumberToProducts part_number:string:index
```
will generate

```
class AddPartNumberToProducts < ActiveRecord::Migration
  def change
    add_column :products, :part_number, :string
    add_index :products, :part_number
  end
end
```
Similarly, you can generate a migration to remove a column from the command line:

```
$ bin/rails generate migration RemovePartNumberFromProducts part_number:string
```
generates

```
class RemovePartNumberFromProducts < ActiveRecord::Migration
  def change
    remove_column :products, :part_number, :string
  end
end
```
You are not limited to one magically generated column. For example:

```
$ bin/rails generate migration AddDetailsToProducts part_number:string price:decimal
```
generates

```
class AddDetailsToProducts < ActiveRecord::Migration
  def change
    add_column :products, :part_number, :string
    add_column :products, :price, :decimal
  end
end
```
If the migration name is of the form "CreateXXX" and is followed by a list of column names and types then a migration creating the table XXX with the columns listed will be generated. For example:

```
$ bin/rails generate migration CreateProducts name:string part_number:string
```
generates

```
class CreateProducts < ActiveRecord::Migration
  def change
    create_table :products do |t|
      t.string :name
      t.string :part_number
    end
  end
end
```
As always, what has been generated for you is just a starting point. You can add or remove from it as you see fit by editing the db/migrate/YYYYMMDDHHMMSS_add_details_to_products.rb file.

Also, the generator accepts column type as references(also available as belongs_to). For instance:

```
$ bin/rails generate migration AddUserRefToProducts user:references
```
generates

```
class AddUserRefToProducts < ActiveRecord::Migration
  def change
    add_reference :products, :user, index: true
  end
end
```
This migration will create a user_id column and appropriate index.

There is also a generator which will produce join tables if JoinTable is part of the name:

```
$ bin/rails g migration CreateJoinTableCustomerProduct customer product
```
will produce the following migration:

```
class CreateJoinTableCustomerProduct < ActiveRecord::Migration
  def change
    create_join_table :customers, :products do |t|
      # t.index [:customer_id, :product_id]
      # t.index [:product_id, :customer_id]
    end
  end
end
```

**Model Generator**
```
$ bin/rails generate model Product name:string description:text
```
will create a migration that looks like this

```
class CreateProducts < ActiveRecord::Migration
  def change
    create_table :products do |t|
      t.string :name
      t.text :description
 
      t.timestamps null: false
    end
  end
end
```

**Writing a migration**

**Creating a Table**
```
create_table :products do |t|
  t.string :name
end
```
which creates a products table with a column called name (and as discussed below, an implicit id column).

**Creating Join table**
`create_join_table :products, :categories`
which creates a categories_products table with two columns called category_id and product_id.

`create_join_table :products, :categories, table_name: :categorization`
will create a categorization table.

**Changing Tables**
```
change_table :products do |t|
  t.remove :description, :name
  t.string :part_number
  t.index :part_number
  t.rename :upccode, :upc_code
end
```
removes the description and name columns, creates a part_number string column and adds an index on it. Finally it renames the upccode column.

**Changing Columns**
`change_column :products, :part_number, :text`
```
change_column_null :products, :name, false
change_column_default :products, :approved, false
```

**Column Modifiers**
Column modifiers can be applied when creating or changing a column:
* limit Sets the maximum size of the string/text/binary/integer fields.
* precision Defines the precision for the decimal fields, representing the total number of digits in the number.
* scale Defines the scale for the decimal fields, representing the number of digits after the decimal point.
* polymorphic Adds a type column for belongs_to associations.
* null Allows or disallows NULL values in the column.
* default Allows to set a default value on the column. Note that if you are using a dynamic value (such as a date), the default will only be calculated the first time (i.e. on the date the migration is applied).
* index Adds an index for the column.
* required Adds required: true for belongs_to associations and null: false to the column in the migration.

**Foreign Keys**
`add_foreign_key :articles, :authors`
This adds a new foreign key to the author_id column of the articles table. The key references the id column of the authors table.

**When Helpers aren't Enough**
`Product.connection.execute('UPDATE `products` SET `price`=`free` WHERE 1')`


**Running migrations**
Rails provides a set of Rake tasks to run certain sets of migrations.

The very first migration related Rake task you will use will probably be rake db:migrate. In its most basic form it just runs the change or up method for all the migrations that have not yet been run. If there are no such migrations, it exits. It will run these migrations in order based on the date of the migration.

**Changing existing migrations**
Occasionally you will make a mistake when writing a migration. If you have already run the migration then you cannot just edit the migration and run the migration again: Rails thinks it has already run the migration and so will do nothing when you run rake db:migrate. You must rollback the migration (for example with rake db:rollback), edit your migration and then run rake db:migrate to run the corrected version.

In general, editing existing migrations is not a good idea. You will be creating extra work for yourself and your co-workers and cause major headaches if the existing version of the migration has already been run on production machines. Instead, you should write a new migration that performs the changes you require. Editing a freshly generated migration that has not yet been committed to source control (or, more generally, which has not been propagated beyond your development machine) is relatively harmless.

**Further Reading**
<http://edgeguides.rubyonrails.org/active_record_migrations.html>