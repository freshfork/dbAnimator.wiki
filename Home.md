### Operational Notes

By default, the Load and Proc modules are dependent on 10 million rows of data in the TestTransaction table. If this number is reduced in Load for any reason, then a corresponding change must be made in Proc, such that the selection/update transactions continue to match valid rows.

#### SQL Helper Scripts

Several scripts in the SQL directory can help with database management.

If the data load process is interrupted, the partially loaded data should be removed in preparation for a restart. The `Delete.txt` script contains options for removal. Table truncation is probably the most efficient.

If desired, the Amount field can be reset to zero amount with the `ResetAmounts.txt` script.

To check progression of an initialized table, run the `CountOverZero.txt` script. A simple count of items with Amount over zero is returned.

#### Database Connection

If attempting to connect to a development version of SQL Server (SQL Express), run the _SQL Server Configuration Manager_, open the SQL Server Network Configuration item, then select Protocols for MSSQLSERVER. Enable TCP/IP.

If attempting to connect to a Windows server from a Macintosh, specify the server by IP address. Otherwise, the _hosts _file would need an entry to map the server name to an address.

#### Frequently Asked Questions

Does this repository contain the original Database Hammer (DBHammer) code? No.