### Operational Notes

To get started, download this repository to your local machine. To use any of the branches, build with Visual Studio. For example, if you prefer C#, compile the Load and Proc modules in the CSharp folder.

Out of the box, the Load module will install 10 millions rows of data into a predefined table (see the createdb script in the SQL directory) on the database server. After completing that step and verifying that the table has 10 million rows, you can then run the Proc module which performs a 50-50 mix of predefined update and select transactions. When ready to step up the transaction rate, there are four ways to accomplish that: 1) increase the thread instance count, 2) reduce the interval time, 3) increase the number of application instances, and/or 4) run the Proc executable on additional computers. 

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

Does this repository contain the original Database Hammer (DBHammer) code? No. The VB6 is an updated variant with several improvements.