## Records

In PawnDB, a record has 2 parts, a unique record key, and a structured data tuple.

All records in PawnDB are static, that is a record must have fixed memory footprint in memory, and they must be able to be constantly constructed.

## Record Key

Record keys are unique on any table in PawnDB.

Record key must have the following traits:

* Eq
* Serializable

## Record Tuple

Record tuples are the actual data payload of a record in PawnDB.

Record tuple must have the following traits:

* Serializable
