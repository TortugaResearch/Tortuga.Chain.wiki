# New Features

We've added a couple of features for scenarios that are not well covered by our normal patterns.

## Generic Database Support

The new GenericDbDataSource allows you to use the Chain materializers against any System.Data compatible database driver. This includes OleDB, ODBC, Oracle, and anything else that offers a DbConnection, DbCommand, and DbParameter subclass.

You can create a generic data source using either a `DbProviderFactory` or generic type parameters:

    new GenericDbDataSource(SqlClientFactory.Instance, "connectionString);
    new GenericDbDataSource<SqlConnection, SqlCommand, SqlParameter>(connectionString);

We recommend using the DbProviderFactory as it prevents you from accidentally creating mismatched pair such as a SqlCommand with a SQLiteConnection.

### Capabilities 

The generic data source is severely limited. It only exposes the raw SQL command builder. 

## Class 0 Database

A class 0 database is one that only exposes raw SQL commands. Data sources that meet this criteria are marked with the `IClass0DataSource` interface.

With great care you can write ANSI SQL that can works against multiple databases, but it is quite difficult when you start factoring in things like schemas and case sensitivity. 
