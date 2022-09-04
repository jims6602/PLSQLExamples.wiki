Welcome to the PLSQLExamples wiki!

***

# DataTypes  
### NUMBER(precision, scale)  

Fixed-point or floating-point number with the absolute value in range 1E-130 to (but not including) 1.0E126. A NUMBER variable can also represent 0

Precision is the total number of digits. The scale is the number of digits after the decimal point.

Example:  
NUMBER(7,5): 12.12345  
NUMBER(5,0): 12345 

### PL/SQL User-Defined Subtypes  
A subtype is a subset of another data type, which is called its base type. 
A subtype has the same valid operations as its base type, but only a subset of its valid values.

PL/SQL predefines several subtypes in package STANDARD. For example, PL/SQL predefines the subtypes CHARACTER and INTEGER as follows 

# Time  

There are three datatypes you can use to work with dates and times:   

**DATE**—This datatype stores a date and a time, resolved to the second. It does not include the time zone. 
DATE is the oldest and most commonly used datatype for working with dates in Oracle applications.

**TIMESTAMP**—Timestamps are similar to dates, but with these two key distinctions: (1) you can store 
and manipulate times resolved to the nearest billionth of a second (9 decimal places of precision), 
and (2) you can associate a time zone with a time stamp, and Oracle Database will take that time zone
into account when manipulating the time stamp.

**INTERVAL**—Whereas DATE and TIMESTAMP record a specific point in time, INTERVAL records and computes a time duration. You can specify an interval in terms of years and months, or days and seconds. 

An INTERVAL YEAR TO MONTH literal is defined in syntax:  

INTERVAL '[+|-][y][-m]' [YEAR[(years_precision)])] [TO MONTH]  
where

+, optional, specifies if the time interval is positive, the default is positive.  
-, optional, specifies if the time interval is positive.  
y, optional, the number of years.  
m, optional, the number of months. TO MONTH must be added if you supply years and months.  
years_precision, optional, precision for the years, the default is 2.  

# Arrays  
The PL/SQL programming language provides a data structure called the VARRAY, which can store a fixed-size sequential collection of elements of the same type

### Creating a Varray Type  

A varray type is created with the CREATE TYPE statement. You must specify the maximum size and the type of elements stored in the varray.  

The basic syntax for creating a VARRAY type at the schema level is −  
CREATE OR REPLACE TYPE varray_type_name IS VARRAY(n) of <element_type>  

Where,  
varray_type_name is a valid attribute name,  
n is the number of elements (maximum) in the varray,  
element_type is the data type of the elements of the array.   

# Subprograms  

PL/SQL subprograms are named PL/SQL blocks that can be invoked with a set of parameters. PL/SQL provides two kinds of subprograms −

* Functions − These subprograms return a single value; mainly used to compute and return a value.

* Procedures − These subprograms do not return a value directly; mainly used to perform an action.

# Cursors

A cursor is a pointer to this context area. PL/SQL controls the context area through a cursor. A cursor holds the rows (one or more) returned by a SQL statement.

### Implicit Cursors  

Whenever a DML statement (INSERT, UPDATE and DELETE) is issued, an implicit cursor is associated with this statement. For INSERT operations, the cursor holds the data that needs to be inserted. For UPDATE and DELETE operations, the cursor identifies the rows that would be affected.  

* %FOUND
Returns TRUE if an INSERT, UPDATE, or DELETE statement affected one or more rows or a SELECT INTO statement returned one or more rows. Otherwise, it returns FALSE.
 
* %NOTFOUND
The logical opposite of %FOUND. It returns TRUE if an INSERT, UPDATE, or DELETE statement affected no rows, or a SELECT INTO statement returned no rows. Otherwise, it returns FALSE.
 
* %ISOPEN
Always returns FALSE for implicit cursors, because Oracle closes the SQL cursor automatically after executing its associated SQL statement.
 
* %ROWCOUNT
Returns the number of rows affected by an INSERT, UPDATE, or DELETE statement, or returned by a SELECT INTO statement.
 
### Explicit Cursors  

Explicit cursors are programmer-defined cursors for gaining more control over the context area. An explicit cursor should be defined in the declaration section of the PL/SQL Block. It is created on a SELECT Statement which returns more than one row.

# Records  
A record is a data structure that can hold data items of different kinds. Records consist of different fields, similar to a row of a database table.

### Table-Based Records  
The %ROWTYPE attribute enables a programmer to create table-based and cursor based records.

### Cursor-Based Records  
With this cursor based method we get the data from the database using a cursor. When we uses the cursor fetch method retrieve table row(s) from database then store the data in record to access the data later. 

### User-Defined Records  
PL/SQL provides a user-defined record type that allows you to define the different record structures. These records consist of different fields. 

# Exceptions
 An exception is an error condition during a program execution. PL/SQL supports programmers to catch such conditions using EXCEPTION block in the program and an appropriate action is taken against the error condition.

### System-defined Exceptions
Named system exceptions are exceptions that have been given names by PL/SQL. They are named in the STANDARD package in PL/SQL and do not need to be defined by the programmer.

### User-defined Exceptions  
PL/SQL allows you to define your own exceptions according to the need of your program.  

# Collections  
A collection is an ordered group of elements having the same data type. Each element is identified by a unique subscript that represents its position in the collection.

### Index-By Table Collections  
An index-by table (also called an associative array) is a set of key-value pairs. Each key is unique and is used to locate the corresponding value. The key can be either an integer or a string.

# REFERENCES
[java2 - INTERVAL YEAR TO MONTH](http://www.java2s.com/Book/Oracle/Data-Types/INTERVAL_YEAR_TO_MONTH.htm)  
[oracle - Understanding Time](http://www.oracle.com/technetwork/issue-archive/2012/12-jan/o12plsql-1408561.html)