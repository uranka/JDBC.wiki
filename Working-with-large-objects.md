The JDBC API has support for working with large objects stored in a database.   
The type of a large object could be one of the following:
* Binary Large Object (Blob)
* Character Large Object (Clob)
* National Character Large Object (NClob)   
   
The database usually stores the data for a LOB not in a database itself but at some other location. It stores a reference to the location of the LOB value (locator).   
Whether a LOB column's data is stored with the table or at other location is determined by the DBMS. For example, if the size of a LOB is smaller than 10k, DBMS may decide to store data in the table. Otherwise it will store it at some other location and the table will store a locator instead.  
Locator for a LOB has some other information such as it knows the length of the data.  

  
A **Blob** is used to store binary data.   
A **Clob** is used to store character data.   
A **NClob** is used to store Unicode character data.   

Data type for Blob in MySQL DBMS is **BLOB**.   
Data type for Clob in MySQL DBMS is **TEXT**.
