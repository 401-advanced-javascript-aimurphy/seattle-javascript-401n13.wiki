# SQL = **S**tructured **Q**uery **L**anguage or NoSQL?
###### _SQL-- allows you to write queries, not a database itself._
![data models from Highly Scalable Blog](https://highlyscalable.files.wordpress.com/2012/02/overview2.png)
## SQL  is for Relational DBs 
###### (_example: Postgres_)
* Data is stored in clear schema relations; tables
* Numbered rows of clearly defined data
* Great for **dynamic** data that is used on different parts of app a lot; heavy-duty transactional traffic
* Allows DB query for info: SELECT _category_ FROM _table_;
* Vertically scalable by increasing horsepower of hardware

## NoSQL is for Distributed, non-relational DBs 
###### (_example: MongoDB_)
* Data is stored in "collections" of JSON-looking docs; docs have no uniform structure and no relations unless manually implemented. _dynamic schema for unstructured data_
* Key-value pairs, graph databases or wide-valued stores
* Great for data that is **read** a lot but not updated a lot--static?
* Great for heavily used features that **display** lots of data--fast.
* Horizontally scalable by increasing the number of machines

sources:

[the geek stuff: SQL vs NoSQL](https://www.thegeekstuff.com/2014/01/sql-vs-nosql-db/?utm_source=tuicool)

[highly scalable blog: noSQL data modeling techniques](https://highlyscalable.wordpress.com/2012/03/01/nosql-data-modeling-techniques/)