Requirements: 
international character set support; 
long text fields (memo) with LF/CR inside, 
async calls support;
a way to obtain/access/modify/interact with databases entities like tables, fields, stored procedures , views...
bug free, 
open source.

Would be nice support of other kind of fields pictures, binaries, etc. (Generally, large data objects)

Just a note: the ODBC implementation should be able to convert fields to RED datatypes or to plain text if a forced "no conversion" is required.

Information on ODBC can be found here:
https://docs.microsoft.com/en-us/sql/odbc/reference/odbc-programmer-s-reference
A R3 ODBC implementation can be found here:
https://github.com/gurzgri/r3/tree/odbc

(Note: There is talk about a community bounty for this DEV GOAL worth some 300 USD)