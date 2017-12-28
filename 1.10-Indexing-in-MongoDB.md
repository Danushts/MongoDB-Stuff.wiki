In MongoDB, indexes plays a vital role in efficiently execution of the queries. Basically, if no index is defined in MongoDB, then it has to scan every document of a given collection. Hence, MongoDB uses index to reduce the number of documents to be scanned in a given collection. In fact, MongoDB's index is more or less similar to the indexes used in other relational databases.

## Default Index

Mongodb provides a default index named **_id** which acts as a primary key to access any document in a collection. The **_id** index prevents clients from inserting two documents with the same value for the **_id** field's.

## Creating an Index using createIndex()

**db.collection.createIndex( <key and index type specification>, <options> )** or 
**db.collection_name.createIndex({field : value })**

**Example : **

db.student.createIndex({regNo : 1})

We can also create Index on multiple fields by running a single command. The command will be : 

db.student.createIndex({regNo : 1, address : -1})

**NOTE : 	MongoDB indexes use a B-tree data structure.**

# Index Types

MongoDB provides a number of different index types to support specific types of data and queries.

## Single Field

In addition to the MongoDB-defined **_id** index, MongoDB supports the creation of user-defined ascending/descending indexes on a single field of a document.

![](https://image.ibb.co/fX89Mb/I1.png)

For a single-field index and sort operations, the sort order (i.e. ascending or descending) of the index key does not matter because MongoDB can traverse the index in either direction.

**Example :** 

{

"_id": ObjectId("570c04a4ad233577f97dc459"),

"score": 1034,

"location": { state: "NY", city: "New York" }

}

### db.records.createIndex( { "location.state": 1 } )

The created index will support queries that select on the field location.state, such as the following:

db.records.find( { "location.state": "CA" } )

db.records.find( { "location.city": "Albany", "location.state": "NY" } )

## Compound Index

MongoDB also supports user-defined indexes on multiple fields, i.e. compound indexes.

The order of fields listed in a compound index has significance. For instance, if a compound index consists of **{ userid: 1, score: -1 },** the index sorts first by userid and then, within each userid value, sorts by score.

![](https://image.ibb.co/nDDUnG/CI.png)

**NOTE : **

The value of the field in the index specification describes the kind of index for that field. For example, a value of 1 specifies an index that orders items in ascending order. A value of -1 specifies an index that orders items in descending order.

## Multikey Index

 These multikey indexes allow queries to select documents that contain arrays by matching on element or elements of the arrays. 

![](https://image.ibb.co/bHJ1HG/MI.png)

NOTE : 

![](https://image.ibb.co/jVD1HG/typeofindex.png)