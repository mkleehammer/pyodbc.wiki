To connect to SQL Server on Mac OSX, you will need both an ODBC driver manager and an ODBC driver, as well as access to an SQL Server instance.

It is preferable to "pip install" pyodbc only after installing unixODBC, although this is not required.  The pyodbc `setup.py` script uses unixODBC if it is available.

For ARM64 (M1) Macs, it's important to ensure that pyodbc, the driver manager, and the driver are all compiled against ARM64.  Keep in mind that Microsoft drivers support ARM64 from [version 17.8](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/install-microsoft-odbc-driver-sql-server-macos) onwards only.

### Install the driver manager unixODBC

Most easily done using `homebrew`, the Mac package manager:
```
brew update
brew install unixodbc
```
Check the installation by running `odbcinst -j`.  On Intel x64 Macs, the odbcinst.ini and odbc.ini files will typically be in directory `/usr/local/etc/`.  On ARM64 (M1) Macs, the .ini files will typically be in directory `/opt/homebrew/etc/`.


### Option 1 - Using the Microsoft drivers

Install the latest Microsoft drivers using the instructions [here](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/install-microsoft-odbc-driver-sql-server-macos), e.g.:
```
brew tap microsoft/mssql-release https://github.com/Microsoft/homebrew-mssql-release
brew update
HOMEBREW_ACCEPT_EULA=Y brew install msodbcsql18 mssql-tools18
```
Ideally, only at this point would you "pip install" pyodbc (i.e. after installing unixODBC).  Then, you should be able to connect to your SQL Server instance as usual, e.g.:
```
import pyodbc
cnxn = pyodbc.connect('DRIVER={ODBC Driver 18 for SQL Server};SERVER=myinstancename;UID=myuser;PWD=mypassword')
crsr = cnxn.cursor()
rows = crsr.execute("select @@VERSION").fetchall()
print(rows)
crsr.close()
cnxn.close()
```

### Option 2 - Using the FreeTDS driver

#### Install FreeTDS

```
brew update
brew install freetds
```

#### Edit the freetds.conf configuration file

Ensure the `freetds.conf` file is located in directory `/usr/local/etc/` (newer versions of brew install this file in the /opt/homebrew/etc/ directory!), which will be a symlink to the actual file as installed by Homebrew.  Check the specific location of the `freetds.conf` file by running `tsql -C`.  The default file already contains a standard example configuration, but all you need to do is add your server information to the end, as follows:

```
[MYMSSQL]
host = mssqlhost.xyz.com
port = 1433
tds version = 7.3
```
There are other key/value pairs that can be added but this shouldn't usually be necessary, see [here](http://www.freetds.org/userguide/freetdsconf.html) for details. The `host` parameter should be either the network name (or IP address) of the database server, or "localhost" if SQL Server is running directly on your Mac (e.g. using [Docker](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker)).  A TDS version of 7.3 should be OK for SQL Server 2008 and newer, but bear in mind you might need a different value for older versions of SQL Server.  For more information on TDS protocol versions see [Choosing a TDS protocol version](https://www.freetds.org/userguide/ChoosingTdsProtocol.html).  Do not use TDS versions 8.0 or 9.0 though, which are essentially obsolete aliases for versions 7.1 and 7.2.  Their use is discouraged.

Test the connection using the `tsql` utility, e.g. `tsql -S MYMSSQL -U myuser -P mypassword`.  If this works, you should see the following:

```
locale is "en_US.UTF-8"
locale charset is "UTF-8"
using default charset "UTF-8"
1>
```
At this point you can run SQL queries, e.g. "SELECT @@VERSION" but you'll need to enter "GO" on a separate line to actually execute the query.  Type `exit` to get out of the interactive session.

#### Edit the odbcinst.ini and odbc.ini configuration files

Run `odbcinst -j` to get the location of the `odbcinst.ini` and `odbc.ini` files (older installations of brew in the directory `/usr/local/etc/`, newer installations in /opt/homebrew/etc/). Edit `odbcinst.ini` to include the following:

```
[FreeTDS]
Description=FreeTDS Driver for Linux & MSSQL
# Old brew installation:
# Driver=/usr/local/lib/libtdsodbc.so
# Setup=/usr/local/lib/libtdsodbc.so
# New installation:
Driver=/opt/homebrew/lib/libtdsodbc.so
Setup=/opt/homebrew/lib/libtdsodbc.so
UsageCount=1
```

Edit `odbc.ini` to include the following:

```
[MYMSSQL]
Description         = Test to SQLServer
Driver              = FreeTDS
Servername          = MYMSSQL
```
Note, the "Driver" is the name of the entry in `odbcinst.ini`, and the "Servername" is the name of the entry in `freetds.conf` (not a network name). There are other key/value pairs that can be included, see [here](http://www.freetds.org/userguide/OdbcConnAttr.html) for details.

Check that all is OK by running `isql MYMSSQL myuser mypassword`. You should see the following:

```
+---------------------------------------+
| Connected!                            |
|                                       |
| sql-statement                         |
| help [tablename]                      |
| quit                                  |
|                                       |
+---------------------------------------+
```
You can enter SQL queries at this point if you like.  Type `quit` to exit the interactive session.

#### Connect with pyodbc

It should now be possible to connect to your SQL Server database using pyodbc, for example:
```
import pyodbc
# the DSN value should be the name of the entry in odbc.ini, not freetds.conf
cnxn = pyodbc.connect('DSN=MYMSSQL;UID=myuser;PWD=mypassword')
crsr = cnxn.cursor()
rows = crsr.execute("select @@VERSION").fetchall()
print(rows)
crsr.close()
cnxn.close()
```


#### Connecting without defining a DSN

If you don't want to define a DSN in `odbc.ini`, you can reference the driver entry you added to `odbcinst.ini`.

E.g.:

```python
cnxn = pyodbc.connect(
    server="my-server.com",
    database="mydb",
    user='myuser',
    tds_version='7.4',
    password="mypassword",
    port=1433,
    driver='FreeTDS'
)
```

Note: in this case you may need to specify all necessary TDS parameters in `pyodbc.connect`.

#### Connecting without modifying `odbcinst.ini` or `odbc.ini`

If you want to avoid modifying both `odbc.ini` and `odbcinst.ini`, you can just specify the driver file location in the `driver` parameter in `pyodbc.connect`.

E.g.:

```python
cnxn = pyodbc.connect(
    server="my-server.com",
    database="mydb",
    user='myuser',
    tds_version='7.4',
    password="mypassword",
    port=1433,
    driver='/usr/local/lib/libtdsodbc.so'
)
```
