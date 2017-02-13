Objective:
- This extension was designed to be used during JEE application on-boarding phase, to help avoid missing tables/db objects.
This is very useful for instance in a Function Point measurement context.

When should it be used?
  > During the initial analysis iteration in order to help detect incomplete database code delivery
  > Once detected, the reported missing db objects are supposed to be replaced with the actual database artifacts by completing the DB code delivery and rerunning the analysis.
Note that “missing tables” have no columns.

How the extension works:
The extension tries to detects missing tables & procedures by scanning JPA Annotations and dynamic SQL calls like JDBC prapareStatement or prepareCall... (see list below).
If the table / procedure is not part of the database source code of the application being analyzed, then the extension creates a “Missing Table” or “Missing Procedure” artifacts.
The extension also creates a link to the “Missing” artifact (Use, Call…).

The extension is based on sqlparse (https://github.com/andialbrecht/sqlparse) and plyj (https://github.com/musiKk/plyj).

List of java sql method currently parametrized inside the exension and for which the embedded SQL will be scanned (if needed, this list can easily be enriched directly in the extension source code of the extension):
- java.sql.Statement.executeUpdate()
- java.sql.Statement.addBatch()
- java.sql.Statement.execute()
- java.sql.Statement.execute()
- java.sql.Statement.execute()
- java.sql.Statement.executeQuery()
- java.sql.Statement.executeUpdate()
- java.sql.Statement.executeUpdate()
- java.sql.Statement.executeUpdate()
- java.sql.Connection.nativeSQL()
- java.sql.Connection.prepareCall()
- java.sql.Connection.prepareCall()
- java.sql.Connection.prepareCall()
- java.sql.Connection.prepareStatement()
- java.sql.Connection.prepareStatement()
- java.sql.Connection.prepareStatement()
- java.sql.Connection.prepareStatement()
- java.sql.Connection.prepareStatement()