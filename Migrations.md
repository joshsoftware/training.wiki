 
- What are models?

When we generate model using command 

    rails g model <model name>

Migration for generating corresponding table is generated (For Active record i.e for sql databases). Table name is always plural.

Creating a migration Here's an example of a migration:
    
    class CreateProducts < ActiveRecord::Migration  
      def change  
        create_table :products do |t|  
        t.string :name  
        t.text :description  

        t.timestamps null: false  
      end  
    end  
  end

Here timestamps is added default which is nothing but created_at and updated_at

This migration adds a table called products with a string column called name and a text column called description. 

A primary key column called id will also be added implicitly, as it's the default primary key for all Active Record models. 

The timestamps macro adds two columns, created_at and updated_at. These special columns are automatically managed by Active Record if they exist.

But after generating model if you check in database table is not created because here migration file is created but schema is not updated 

When you run command 

    rake db:migrate 

then table is created in database specified in your database.yml. Every migration file starts with some number. That number is nothing but timestamp (i.e. unique for each file) when you run rake db:migrate schema file is updated. In schema file version is maintained which is nothing but timestamp of your latest migration.

So when next time when you run migration it runs all migration after this version (timestamp)

So if you run migration once that will never be ran so never edit your migration file once you run it.


Reversing migrations Note that we define the change that we want to happen moving forward in time. Before this migration is run, there will be no table. After, the table will exist. Active Record knows how to reverse this migration as well: if we roll this migration back, it will remove the table.
f you wish for a migration to do something that Active Record doesn't know how to reverse, you can use reversible:

    class ChangeProductsPrice < ActiveRecord::Migration
      def change
        reversible do |dir|
          change_table :products do |t|
            dir.up   { t.change :price, :string }
            dir.down { t.change :price, :integer }
          end
        end
      end
    end

Alternatively, you can use up and down instead of change:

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

- Rolling back migration
    
    rake db:rollback STEP = <number of migrations to rollback>

  Avoid rolling back migration if your application is deployed.



Further examples

Type in 
    rails generate migration AddPartNumberToProducts 

This will create an empty but appropriately named migration:

    class AddPartNumberToProducts < ActiveRecord::Migration
      def change
      end
    end


If the migration name is of the form "AddXXXToYYY" or "RemoveXXXFromYYY" and is followed by a list of column names and types then a migration containing the appropriate add_column and remove_column statements will be created.

    $ rails generate migration AddPartNumberToProducts part_number:string 

will generate

    class AddPartNumberToProducts < ActiveRecord::Migration
      def change
        add_column :products, :part_number, :string
      end
    end


If you'd like to add an index on the new column, you can do that as well:
    
    $ rails generate migration AddPartNumberToProducts part_number:string:index

will generate

    class AddPartNumberToProducts < ActiveRecord::Migration
      def change
        add_column :products, :part_number, :string
        add_index :products, :part_number
      end
    end


Similarly, you can generate a migration to remove a column from the command line:
    
    $ rails generate migration RemovePartNumberFromProducts part_number:string

generates

    class RemovePartNumberFromProducts < ActiveRecord::Migration
      def change
        remove_column :products, :part_number, :string
      end
    end


    $ rails generate migration AddDetailsToProducts part_number:string price:decimal

generates

    class AddDetailsToProducts < ActiveRecord::Migration
      def change
        add_column :products, :part_number, :string
        add_column :products, :price, :decimal
      end
    end

**TODO Adding reference of another table (After associations)**
 