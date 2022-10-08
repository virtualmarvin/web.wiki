## Connecting

We have opted to use Postgres for the database and it has been tested locally with 15.4 version of Postres.

Simplest way to connect to the Azure database is with [Microsoft's Azure Data Studio](https://learn.microsoft.com/en-us/sql/azure-data-studio/download-azure-data-studio?view=sql-server-ver16)

After installing you will have to install the postgres extension. You do this in the same way you would install an extension with VSCode. 

Once you have this installed its a simple case of selecting a new connection and entering your postgres connection details

> note: for local postgres connection you do not need to add the port number in the server field, `localhost` is enough here.

## Databases

You can choose between *MSSQL* or *PostgreSQL* databases and both connection strings have entries in the `appsettings.json` file.   
You can switch between the two by setting the `ActiveConnectionString` value to the name of the connection string that you want to use.

Select `MssqlConnection` | `PostgresConnection` depending on which one you want to use.


## Postgres

> Tested with Postgres version for windows 14.5.1

You'll have to remove any existing migration you did for MSSQL and then you can do this in the package manager:

```powershell
Add-Migration InitialPersistedGrantDbMigration -c ApplicationDbContext -o Data/Migrations

update-database
```

Now run project and it will use postgres


