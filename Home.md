Welcome to the CreateDataDictionary wiki!

Features:
   * Creates worksheet for every table within the database
   * Each table sheet contains the extended property information for the table and each column in the table
      * Each column also lists the data type, maximum length, and whether or not the column is a part of the key
   * A sheet is created "MissingDescriptions" for objects (tables and/or columns) that are missing description extended properties.
      * Each row, when a description is written, also generates a SQL statement that can be used to generate the extended property on the database
   * A sheet is created "DbObjects" which describes parameter information for the database's stored procedures and functions.
   * Feature to exclude specific tables from the data dictionary.  This could be for reasons such as, they are temporary tables, development specific tables, or tables that (somehow) made it into production that shouldn't have ***gasp***
