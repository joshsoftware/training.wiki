### Querying
* To retrieve objects from the database, Active Record provides several finder methods.
* These finder methods will generate SQL query and may or may not accept values.
* Finder methods are called on Model class.
* All of the finder methods return an instance of ActiveRecord::Relation.
* These finder methods can be chained to generate complex queries.
* Active Record will optimize query for us. 

### Retrieving a Single Object
1. find : retrieve using primary key returns corresponding Model object when found else raises ActiveRecord::RecordNotFound
2. first: fetch first record using ordering
3. last: fetch last record using ordering
4. take: fetch records without ordering (multiple records possible)
5. find_by: use conditions to retrieve records using field names

### Retrieving Multiple Objects in Batches
  * #### Why retrieve in batches

  * #### How to retrieve in batches
    1. find_each
    2. find_in_batches

    * Default `batch_size` for both find_each and find_in_batches is 1000 records.
    * By default, records are fetched in ascending order of the primary key, which must be an integer.
    * Both methods accept `batch_size` and `start` to specify number of records in a batch and start option allows you to configure the first ID of the sequence.

### Conditions using where
  * String conditions
  * Hash Conditions
  * Array Conditions

### Joins
### Ordering
### Select
### Limit and Offset
### Group
### Useful finder methods
  * pluck
  * exists?
### Calculations
### N+1 problem and includes
### Scopes
Scoping allows you to specify commonly-used queries which can be referenced as method calls on the association objects or models.
* using lambda
* using Class methods

### Dynamic Finders
* find_or_create_by
* find_or_initialize_by

http://guides.rubyonrails.org/active_record_querying.html