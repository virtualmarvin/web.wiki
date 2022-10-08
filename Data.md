# Connecting

We have opted to use Postgres for the database and it has been tested locally with 15.4 version of Postres.

Simplest way to connect to the Azure database is with [Microsoft's Azure Data Studio](https://learn.microsoft.com/en-us/sql/azure-data-studio/download-azure-data-studio?view=sql-server-ver16)

After installing you will have to install the postgres extension. You do this in the same way you would install an extension with VSCode. 

Once you have this installed its a simple case of selecting a new connection and entering your postgres connection details

> note: for local postgres connection you do not need to add the port number in the server field, `localhost` is enough here.


