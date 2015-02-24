## Scheduled Stream Exporter
This virtual sensor exports the data it receives to the database of your choice at intervals determined by the parameters. This can be interesting when debugging your GSN configuration or to easily back up critical data on an independent machine. It can also be used to log unexpected events for later off-line, manual analysis. It can receive any number of input streams. Each one will be saved into a separate table named after the input stream.

The rate and start-time parameters specify the output schedule.  The remaining parameters specify the target database. 

It requires a JDBC URL and a user name and password so that it knows where is the database server and how to authenticate. This virtual sensor inserts the data into the specified table. If the table doesn't exist, GSN first create the table and if the table exists, GSN first verifies the structure of the table with the structure of the produced stream elements. If the structure matches, GSN starts inserting data into the table otherwise it stops with an error message to inform the user about the incompatible structures.

Parameters:
 * _rate_ The interval between output in milliseconds.
 * _start-time_ Starting time for virtual sensor output.
 * _url_ A JDBC url that specifies how to connect to the database server.
 * _driver_ The jdbc driver to be used to connect to the database.
 * _user_ The user name for authentication with database server.
 * _password_ The password for authentication with database server.
 * _table_ The name of the table into which GSN will store the sensor data

Example:

```xml
<class-name>gsn.vsensor.ScheduledStreamExporterVirtualSensor</class-name>
	<init-params>
		<param name="url">jdbc:mysql://localhost:3306/csaw</param>
		<param name="user">root</param>
		<param name="password">URthe1</param>
		<param name="driver">com.mysql.jdbc.Driver</param>
		<param name="table">multiformat_summary</param>
		<param name="rate">600000</param>
		<param name="start-time">2009-10-5T14:59:30.000+11:00</param>
	</init-params>
 ...
```