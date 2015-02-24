The SensorScope listener is a server application that comes with GSN. It is used to collect data from [SensorScope](http://sensorscope.epfl.ch/index.php/Main_Page) stations. The server listens on a TCP port for incoming data and writes that data to CSV files on a local folder. The listener creates one CSV file for each station being monitored and, for which, data is received.

The acquired data can then be loaded into GSN using a [CSV wrapper](CSV-Wrapper).

##Configuration

Configuration is done through the file "conf/sensorscope_server.properties". You need to provide the port number on which to listen, the name of the folder to store data and the string to use for empty data.

```sh
serverPort=33333
csvFolder=logs
nullString=null
```

##Running

The listener can be run independently from GSN using the following command:

```sh
ant sensorscope-server 
```
