Objective:
- This extension was designed to be used during JEE application on-boarding phase, to avoid missing tables/db objects.
This is very useful for instance in a Function Point measurement context.

When should it be used?
  > During the initial analysis iteration in order to help detect incomplete database code delivery
  > Once detected, the reported missing db objects are supposed to be replaced with the actual database artifacts by completing the DB code delivery and rerunning the analysis.
Note that “missing tables” have no columns.

How the extension works:
The extension tries to detects missing tables & procedures by scanning JPA Annotations and dynamic SQL calls like JDBC prapareStatement or prepareCall...
If the table / procedure does not exist in the KB then the extension creates a “Missing Table” or “Missing Procedure” artifacts.
The extension also creates a link to the “Missing” artifact (Use, Call…)

The extension is based on sqlparse (https://github.com/andialbrecht/sqlparse) and plyj (https://github.com/musiKk/plyj).

Authors:
Julien Godfroid,
Pierre-Denis Vanduynslager,
José Artéro