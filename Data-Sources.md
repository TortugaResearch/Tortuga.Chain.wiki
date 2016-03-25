# Data Sources

At the beginning of every chain is a `DataSource`. A normal data source represents an abstract connection to the database. The key word here is 'abstract'; this is not an actual connection but rather all of the information needed to create and manage one.

Normally an application will only have one instance of a data source per connection string. This is important, as the data source needs to cache information about your database and application. 

## Basic Configuration

Most of the time, all of the configuration needed to create a data source can be found with a normal ADO.NET style connection string. The connection string can be passed to the constructor as a `String` or the appropriate subclass of `DbConnectionStringBuilder`. Optionally you can also provide a name for the data source. The name has no effect, but may be useful for logging.

On the .NET Framework, data sources also provide a factory method called `CreateFromConfig` for reading the connection string from the app.config file. (This is not available on UWP.)

### Advanced Configuration

For some databases, you may override connection settings beyond those offered by the connection string. For example, for SQL Server you can alter `dataSource.Settings.ArithAbort` and `dataSource.Settings.XactAbort`. These overrides are applied each time a connection is opened by the data source.

The `Settings` object is database specific and will not necessarily be available for all types of data sources.

## Data Source Classifications

Chain is primarily designed to take advantage of the capabilities of a database. Rather than catering to the "lowest common denominator" like many ORMs, we'd rather give you full access to everything your database is capable of supporting.

However, we realize that some projects actually do need database portability. For those project we offer a set of data source classifications, which are expressed in terms of interfaces.

### IClass1DataSource

A class 1 data source provides the necessary functionality to support a repository pattern using CRUD style operations. Briefly these include:

* Database metadata (tables, views, columns, etc.)
* From
* Insert: Single row inserts
* Update: Single row updates
* Upsert: Automatic insert or update as appropriate
* Delete: Single row deletes
* Sql: Raw SQL statements with optional parameters.

Separate pages will be offered to document each of these operations.

### IClass2DataSource

We are still identifying the minimum necessary features to classify something as class 2 data source. The current thought is that it would have to support the following operations:

* Procedure: Execute a stored procedure
* Bulk Insert: For quickly loading a lot of data [Milestone 1.1]
* Function: Query from table-valued functions [Milestone 1.2]
