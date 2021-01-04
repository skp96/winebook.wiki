# Users
|Column Name|Data Type|Details              |
|-----------|---------|---------------------|
|id         |integer  |not null, primary key|
|name       |string   |not null             |
|username   |string   |not null, unique, indexed|
|email      |string   |not null, unique, indexed|
|password   |string   |not null|
|date       |datetime |not null|

* index on username, unique: true
* index on email, unique: true
* has many comments

# Comments
|Column Name|Data Type|Details              |
|-----------|---------|---------------------|
|id         |integer  |not null, primary key|
|body       |string   |not null             |
|author_id  |int   |not null, unique, indexed, foreign key|
|bottle_id  |int   |not null, unique, indexed, foreign key|
|date       |datetime |not null|

* index on author_id, unique:true
* index on bottle_id, unique:true
* author_id references the Users table
* bottle_id references the Bottles table
* belongs to only one user
* belongs to only one bottle

# Bottles
|Column Name|Data Type|Details              |
|-----------|---------|---------------------|
|id         |integer  |not null, primary key|
|name       |string   |not null    |
|description|string   |not null, indexed|
|type      |string   |not null, indexed|
|country_id   |int   |not null, indexed, unique, foreign key|
|date       |datetime |not null|

* index on description
* index on type
* index on country_id, unique:true
* country_id references the Countries table
* has many food pairings (through Pair Joins)
* belongs to a country
* a bottle has many comments

# Pairs Joins
|Column Name|Data Type|Details              |
|-----------|---------|---------------------|
|id         |integer  |not null, primary key|
|bottle_id  |int      |not null, foreign key, unique, indexed|
|food_id    |int      |not null, unique, indexed, foreign key, unique, indexed|
|date       |datetime |not null|

* index on bottle_id, unique:true
* index on food_id, unique:true
* bottle_id references the Bottles table
* food_id references the Food table
* joins table between the Bottle table and Food table

# Foods
|Column Name|Data Type|Details              |
|-----------|---------|---------------------|
|id         |integer  |not null, primary key|
|name       |string   |not null, indexed    |
|date       |datetime |not null|

* index on name
* has many bottles (through Pair Joins)

# Countries
|Column Name|Data Type|Details              |
|-----------|---------|---------------------|
|id         |integer  |not null, primary key|
|country    |string   |not null, indexed |
|date       |datetime |not null|

* index on country
* has many bottles