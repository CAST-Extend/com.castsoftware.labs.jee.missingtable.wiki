Objective:
  > This extension was designed to be used during JEE applications on-boarding phase, to help avoid missing tables/db objects.
This can be very useful for instance in a Function Point measurement context.

When should it be used?
  > During the initial analysis iteration in order to help detect incomplete database code delivery. Once identified by the extension, the missing db objects are supposed to be replaced with the actual database artifacts by completing the DB code delivery and then rerunning the analysis.

How does the extension works?
  > The extension tries to detects missing tables & procedures by scanning JPA Annotations and dynamic SQL calls like JDBC prapareStatement() or prepareCall(): see list below.
If the table / procedure is not part of the database source code of the application being analyzed, then the extension creates a “Missing Table” or a “Missing Procedure” artifacts.
The missing db objects detected by the extension can for instance be visualized in CAST Enlighten.
Note that “missing tables” have no columns.
The extension will also creates a "Use" or "Call" link to this “Missing” artifact.

The extension is based on sqlparse (https://github.com/andialbrecht/sqlparse) and plyj (https://github.com/musiKk/plyj).

On top of the JPA Annotations considered by this extension, you will find below the list of java sql method currently parametrized inside the extension and for which the embedded SQL will be parsed and searched for tables/procedures missing in the applicaion. If required, this list can easily be enriched directly inside the extension's source code:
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