MongoDB consists of a set of databases. Each database again consists of Collections.

                                              MongoDB
                                                 |
                                             Collection
                                                 |
                                              Document

**Database**
  Database in MongoDB is nothing but a container for collections.

**Collections**
  Collection is nothing but a set of MongoDB documents. Being schemaless, any type of Document can be saved in a collection, although similarity is recommended for index efficiency. Document's can have a maximum size of 4MB.

  We can use namespace to logically group and nest collections. For example : There can be one collection named **db.studytonight.users** to save user informations...

  A collection is physically created as soon as the first document is created in it.

  You must be wondering why create multiple collections with different namespace, when we can keep any form or data in a single collection itself. It's because, MongoDB does not index attributes for totally unrelated documents. So it is advised to keep related data in collections.

**Documents**
  Document in MongoDB is nothing but the set of key-value pairs. These documents will have dynamic schema which means that the documents in the same collection do not need to possess the same set of fields.

  Since MongoDB is considered as a schema-less database, each collection can hold different type of objects. Every object in a collection is known as Document, which is represented in a **JSON** like (JavaScript Object Notation) structure(nothing but a list of key-value pair).

![](https://image.ibb.co/mXtAsG/sample_data_mongodb.png)

## MongoDB vs SQL Databases

![](https://image.ibb.co/nhh3CG/SQL_v_s_Non_SQL.png)