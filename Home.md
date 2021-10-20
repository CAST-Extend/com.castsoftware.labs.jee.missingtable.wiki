Welcome to the com.castsoftware.labs.jee.missingtable wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension was designed to be used during JEE applications on-boarding phase, to help avoid missing tables/db objects.
This can be very useful for instance in a Function Point measurement context.


<a name="situation"></a>
# In what situation should you install this extension?
If your application consists of JEE applications or Mainframe applications accessing Database, use this extension to identify tables for which DDL's are missing.

Use Cases of Extension:
- 
During the initial analysis iteration in order to help detect incomplete database code delivery. Once identified by the extension, the missing db objects are supposed to be replaced with the actual database artifacts by completing the DB code delivery and then rerunning the analysis.

1)	It increases the quality of the analysis and reduce the risk the analysis is incomplete.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It has been tested with:    
- CAST AIP 8.3.32  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions
NA

<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio.

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
## What results can you expect?

The extension tries to detects missing tables & procedures by scanning JPA Annotations and dynamic SQL calls like JDBC prapareStatement() or prepareCall(): see list below.
If the table / procedure is not part of the database source code of the application being analyzed, then the extension creates a “Missing Table” or a “Missing Procedure” artifacts.
The missing db objects detected by the extension can for instance be visualized in CAST Enlighten.
Note that “missing tables” have no columns.
The extension will also creates a "Use" or "Call" link to this missing artifact.

The extension is based on sqlparse (https://github.com/andialbrecht/sqlparse) and plyj (https://github.com/musiKk/plyj).

On top of the JPA Annotations considered by this extension, you will find below the list of java sql method currently parametrized inside the extension and for which the embedded SQL will be parsed and searched for tables/procedures missing in the applicaion. If required, this list can easily be enriched directly inside the extension's source code:
 - java.beans.Expression.execute()
 - java.beans.Statement.execute()
 - java.sql.CallableStatement.execute()
 - java.sql.CallableStatement.execute(java.lang.String)
 - java.sql.CallableStatement.execute(java.lang.String,int)
 - java.sql.CallableStatement.execute(java.lang.String,int[])
 - java.sql.CallableStatement.execute(java.lang.String,java.lang.String[])
 - java.sql.CallableStatement.executeBatch()
 - java.sql.CallableStatement.executeLargeBatch()
 - java.sql.CallableStatement.executeLargeUpdate()
 - java.sql.CallableStatement.executeLargeUpdate(java.lang.String)
 - java.sql.CallableStatement.executeLargeUpdate(java.lang.String,int)
 - java.sql.CallableStatement.executeLargeUpdate(java.lang.String,int[])
 - java.sql.CallableStatement.executeLargeUpdate(java.lang.String,java.lang.String[])
 - java.sql.CallableStatement.executeQuery()
 - java.sql.CallableStatement.executeQuery(java.lang.String)
 - java.sql.CallableStatement.executeUpdate()
 - java.sql.CallableStatement.executeUpdate(java.lang.String)
 - java.sql.CallableStatement.executeUpdate(java.lang.String,int)
 - java.sql.CallableStatement.executeUpdate(java.lang.String,int[])
 - java.sql.CallableStatement.executeUpdate(java.lang.String,java.lang.String[])
 - java.sql.Connection.nativeSQL(java.lang.String)
 - java.sql.Connection.prepareCall(java.lang.String)
 - java.sql.Connection.prepareCall(java.lang.String,int,int)
 - java.sql.Connection.prepareCall(java.lang.String,int,int,int)
 - java.sql.Connection.prepareStatement(java.lang.String)
 - java.sql.Connection.prepareStatement(java.lang.String,int)
 - java.sql.Connection.prepareStatement(java.lang.String,int,int)
 - java.sql.Connection.prepareStatement(java.lang.String,int,int,int)
 - java.sql.Connection.prepareStatement(java.lang.String,int[])
 - java.sql.PreparedStatement.execute()
 - java.sql.PreparedStatement.execute(java.lang.String)
 - java.sql.PreparedStatement.execute(java.lang.String,int)
 - java.sql.PreparedStatement.execute(java.lang.String,int[])
 - java.sql.PreparedStatement.execute(java.lang.String,java.lang.String[])
 - java.sql.PreparedStatement.executeBatch()
 - java.sql.PreparedStatement.executeLargeBatch()
 - java.sql.PreparedStatement.executeLargeUpdate()
 - java.sql.PreparedStatement.executeLargeUpdate(java.lang.String)
 - java.sql.PreparedStatement.executeLargeUpdate(java.lang.String,int)
 - java.sql.PreparedStatement.executeLargeUpdate(java.lang.String,int[])
 - java.sql.PreparedStatement.executeLargeUpdate(java.lang.String,java.lang.String[])
 - java.sql.PreparedStatement.executeQuery()
 - java.sql.PreparedStatement.executeQuery(java.lang.String)
 - java.sql.PreparedStatement.executeUpdate()
 - java.sql.PreparedStatement.executeUpdate(java.lang.String)
 - java.sql.PreparedStatement.executeUpdate(java.lang.String,int)
 - java.sql.PreparedStatement.executeUpdate(java.lang.String,int[])
 - java.sql.PreparedStatement.executeUpdate(java.lang.String,java.lang.String[])
 - java.sql.Statement.addBatch(java.lang.String)
 - java.sql.Statement.execute(java.lang.String)
 - java.sql.Statement.execute(java.lang.String,int)
 - java.sql.Statement.execute(java.lang.String,int[])
 - java.sql.Statement.execute(java.lang.String,java.lang.String[])
 - java.sql.Statement.executeBatch()
 - java.sql.Statement.executeLargeBatch()
 - java.sql.Statement.executeLargeUpdate(java.lang.String)
 - java.sql.Statement.executeLargeUpdate(java.lang.String,int)
 - java.sql.Statement.executeLargeUpdate(java.lang.String,int[])
 - java.sql.Statement.executeLargeUpdate(java.lang.String,java.lang.String[])
 - java.sql.Statement.executeQuery(java.lang.String)
 - java.sql.Statement.executeUpdate(java.lang.String)
 - java.sql.Statement.executeUpdate(java.lang.String,int)
 - java.sql.Statement.executeUpdate(java.lang.String,int[])
 - java.sql.Statement.executeUpdate(java.lang.String,java.lang.String[]
 - java.sql.Statement.executeUpdate(java.lang.String,java.lang.String[])
 - org.springframework.jdbc.core.JdbcOperations.batchUpdate(java.lang.String,java.util.Collection,int,org.springframework.jdbc.core.ParameterizedPreparedStatementSetter)
 - org.springframework.jdbc.core.JdbcOperations.batchUpdate(java.lang.String,java.util.List)
 - org.springframework.jdbc.core.JdbcOperations.batchUpdate(java.lang.String,java.util.List,int[])
 - org.springframework.jdbc.core.JdbcOperations.batchUpdate(java.lang.String,org.springframework.jdbc.core.BatchPreparedStatementSetter)
 - org.springframework.jdbc.core.JdbcOperations.batchUpdate(java.lang.String[])
 - org.springframework.jdbc.core.JdbcOperations.execute(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.execute(java.lang.String,org.springframework.jdbc.core.CallableStatementCallback)
 - org.springframework.jdbc.core.JdbcOperations.execute(java.lang.String,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.ResultSetExtractor,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowCallbackHandler,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForInt(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.queryForInt(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForInt(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String,java.lang.Class)
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String,java.lang.Class,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String,java.lang.Object[],int[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcOperations.queryForList(java.lang.String,java.lang.Object[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcOperations.queryForLong(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.queryForLong(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForLong(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcOperations.queryForMap(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.queryForMap(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForMap(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,java.lang.Class)
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,java.lang.Class,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,java.lang.Object[],int[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,java.lang.Object[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForRowSet(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.queryForRowSet(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.queryForRowSet(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcOperations.update(java.lang.String)
 - org.springframework.jdbc.core.JdbcOperations.update(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcOperations.update(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcOperations.update(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter)
 - org.springframework.jdbc.core.JdbcTemplate.batchUpdate(java.lang.String,java.util.Collection,int,org.springframework.jdbc.core.ParameterizedPreparedStatementSetter)
 - org.springframework.jdbc.core.JdbcTemplate.batchUpdate(java.lang.String,java.util.List)
 - org.springframework.jdbc.core.JdbcTemplate.batchUpdate(java.lang.String,java.util.List,int[])
 - org.springframework.jdbc.core.JdbcTemplate.batchUpdate(java.lang.String,org.springframework.jdbc.core.BatchPreparedStatementSetter)
 - org.springframework.jdbc.core.JdbcTemplate.batchUpdate(java.lang.String[])
 - org.springframework.jdbc.core.JdbcTemplate.execute(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.execute(java.lang.String,org.springframework.jdbc.core.CallableStatementCallback)
 - org.springframework.jdbc.core.JdbcTemplate.execute(java.lang.String,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.ResultSetExtractor,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowCallbackHandler,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForInt(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.queryForInt(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForInt(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String,java.lang.Class)
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String,java.lang.Class,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String,java.lang.Object[],int[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcTemplate.queryForList(java.lang.String,java.lang.Object[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcTemplate.queryForLong(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.queryForLong(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForLong(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForMap(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.queryForMap(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForMap(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,java.lang.Class)
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,java.lang.Class,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,java.lang.Object[],int[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,java.lang.Object[],int[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,java.lang.Object[],java.lang.Class)
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,java.lang.Object[],org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.JdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForRowSet(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.queryForRowSet(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.queryForRowSet(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcTemplate.update(java.lang.String)
 - org.springframework.jdbc.core.JdbcTemplate.update(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.JdbcTemplate.update(java.lang.String,java.lang.Object[],int[])
 - org.springframework.jdbc.core.JdbcTemplate.update(java.lang.String,org.springframework.jdbc.core.PreparedStatementSetter)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.batchUpdate(java.lang.String,java.util.Map[])
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.batchUpdate(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource[])
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.execute(java.lang.String,java.util.Map,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.execute(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.execute(java.lang.String,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,java.util.Map,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,java.util.Map,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,java.util.Map,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForInt(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForInt(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForList(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForList(java.lang.String,java.util.Map,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForList(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForList(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForLong(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForLong(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForMap(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForMap(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForObject(java.lang.String,java.util.Map,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForObject(java.lang.String,java.util.Map,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForRowSet(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.queryForRowSet(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.update(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.support.KeyHolder)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.support.KeyHolder,java.lang.String[])
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.batchUpdate(java.lang.String,java.util.Map[])
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.batchUpdate(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource[])
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.execute(java.lang.String,java.util.Map,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.execute(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.execute(java.lang.String,org.springframework.jdbc.core.PreparedStatementCallback)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,java.util.Map,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,java.util.Map,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,java.util.Map,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.ResultSetExtractor)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowCallbackHandler)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForInt(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForInt(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForList(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForList(java.lang.String,java.util.Map,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForList(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForList(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForLong(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForLong(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForMap(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForMap(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForObject(java.lang.String,java.util.Map,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForObject(java.lang.String,java.util.Map,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,java.lang.Class)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.core.RowMapper)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForRowSet(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.queryForRowSet(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.update(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.support.KeyHolder)
 - org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource,org.springframework.jdbc.support.KeyHolder,java.lang.String[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.batchUpdate(java.lang.String,java.util.List)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.batchUpdate(java.lang.String,java.util.List,int[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.batchUpdate(java.lang.String,java.util.Map[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.batchUpdate(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.RowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.query(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForInt(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForInt(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForInt(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForList(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForList(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForList(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForLong(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForLong(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForLong(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForMap(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForMap(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForMap(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,java.lang.Class,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,java.lang.Class,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,java.lang.Class,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.queryForObject(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.update(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.update(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcOperations.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.batchUpdate(java.lang.String,java.util.List)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.batchUpdate(java.lang.String,java.util.List,int[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.batchUpdate(java.lang.String,java.util.Map[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.batchUpdate(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.RowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.query(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForInt(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForInt(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForInt(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForList(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForList(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForList(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForLong(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForLong(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForLong(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForMap(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForMap(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForMap(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,java.lang.Class,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,java.lang.Class,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,java.lang.Class,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.RowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.queryForObject(java.lang.String,org.springframework.jdbc.core.simple.ParameterizedRowMapper,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.update(java.lang.String,java.lang.Object[])
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.update(java.lang.String,java.util.Map)
 - org.springframework.jdbc.core.simple.SimpleJdbcTemplate.update(java.lang.String,org.springframework.jdbc.core.namedparam.SqlParameterSource)
 - org.springframework.jdbc.object.BatchSqlUpdate.update(java.lang.String)
 - org.springframework.jdbc.object.BatchSqlUpdate.update(java.lang.String,java.lang.String)
 - org.springframework.jdbc.object.GenericSqlQuery.execute(java.lang.String)
 - org.springframework.jdbc.object.GenericSqlQuery.execute(java.lang.String,java.util.Map)
 - org.springframework.jdbc.object.MappingSqlQuery.execute(java.lang.String)
 - org.springframework.jdbc.object.MappingSqlQuery.execute(java.lang.String,java.util.Map)
 - org.springframework.jdbc.object.MappingSqlQueryWithParameters.execute(java.lang.String)
 - org.springframework.jdbc.object.MappingSqlQueryWithParameters.execute(java.lang.String,java.util.Map)
 - org.springframework.jdbc.object.SqlFunction.execute(java.lang.String)
 - org.springframework.jdbc.object.SqlFunction.execute(java.lang.String,java.util.Map)
 - org.springframework.jdbc.object.SqlQuery.execute(java.lang.String)
 - org.springframework.jdbc.object.SqlQuery.execute(java.lang.String,java.util.Map)
 - org.springframework.jdbc.object.SqlUpdate.update(java.lang.String)
 - org.springframework.jdbc.object.SqlUpdate.update(java.lang.String,java.lang.String)
 - org.springframework.jdbc.object.UpdatableSqlQuery.execute(java.lang.String)
 - org.springframework.jdbc.object.UpdatableSqlQuery.execute(java.lang.String,java.util.Map)



## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
|2014000|UnknownTable|Missing Table|
|2014001|UnknownColumn|Missing Column|
|2014002|UnknownProcedure|Missing Procedure|
|2014003|UnknownFunction|Missing Function|

## List of links between custom objects
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
|useSelectLink  |Java Method/Constructor|	UnknownTable|	
|useInsertLink  |Java Method/Constructor|	UnknownTable|	
|useUpdateLink  |Java Method/Constructor|	UnknownTable|	
|useDeleteLink  |Java Method/Constructor|	UnknownTable|	
|callLink	|Java Method/Constructor|	UnknownProcedure|		
|callLink	|Java Class with Annotation|	UnknownTable/procedure|		
|useSelectLink  |Java Class with Annotation|	UnknownFunction|		


<a name="graphical"></a>
## Sample graphical view in Enlighten
![LinktoUnknownDBObject](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.missingtable/blob/master/Cobol_To_UnknownDB_Object.JPG)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

NA
<a name="rn"></a>
# Release Notes

## Version 1.0.0-beta1 Release Notes
* Initial version created by Cast labs Community.

## Version 1.0.0 Release Notes
* Updated Inherited categories in the metamodel.
This extension is set as dependant to another labs extension com.castsoftware.labs.cobol.missingtable.

## Version 1.0.1 Release Notes
* Added support to calls to SQL functions.

## Version 1.0.2 Release Notes
* Support to additional frameworks. A report is generated and visible in CMS/CONSOLE.

## Version 1.0.3 Release Notes
* Support to additional frameworks

## Version 1.0.4 Release Notes
* saving sql query to cobol object as property.

## Version 1.0.5 Release Notes
* Fixed a bug.