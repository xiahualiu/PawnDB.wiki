## Record Table

A **record table** in PawnDB is a database table that has a unique table ID and a fixed
number of rows. Each row represents a single record and must meet the following requirements:

* contain a primary key that is used for indexing within the table
* be serializable and deserializable from raw byte streams
* have a fixed size so that rows can be stored in a contiguous, predictable layout

### Primary Key

The primary key for a row must be unique within the table and implement the `Eq` trait.
It is used by the table to quickly locate and compare records.

### Serialization

Every row type stored in a record table must support conversion to and from a raw byte
representation. This allows tables to be persisted, transmitted, or operated on in
a low‑level, efficient manner.