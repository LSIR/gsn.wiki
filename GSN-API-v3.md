## Run the Service

You will need Sbt ([http://www.scala-sbt.org/]) to run the service.
To run the service from the source code follow the following steps:

1 Go to the `gsn-tools` folder
2 Run sbt
```
> sbt
```
3 In the sbt console switch to the gsnweb project:
```
> project gsnweb
```
4 Start the play service, indicate the port:
```
> start 22002
```

## Get All Sensors Metadata
The following call will return metadata of all sensors in the GSN instance:
```
http://localhost:22002/ws/api/sensors
```
The return format is Json (GeoJSON) by default. Each virtual sensor is represented by a Feature object.
```
{"type":"FeatureCollection","features":[
  {"type":"Feature",
   "properties":{
      "vs_name":"WANNENGRAT_WAN7",
      "values":[],
      "fields":[
         {"name":"relative_humidity","type":"double","unit":"%"}, 
         {"name":"air_temperature","type":"double","unit":"°C"},],
      "stats":{"start-datetime":1166623200000,"end-datetime":1442896200000},
      "gps_precision":"10","geographical":"Davos, Switzerland.","slope":"0"},
   "geometry":{"type":"Point","coordinates":[9.788119,46.807626,2399.0]},
  }
]}
```

### Latest Values
The latest sensed values can be obtained by adding the `latestValues=true`. The values are in the values property as an Array.

### Output format
The format can be specified using the ``format` parameter. Supported formats include: `json` `csv` `xml`
For example the `http://localhost:22002/ws/api/sensors?latestValues=true&format=csv` can throw an output similar to this:

```
#vs_name,description,latitude,longitude,altitude,accessProtected,fields,units,types,values
WANNENGRAT_WAN7,"Sensor description","46.807626","9.788119","2399","false","relative_humidity|air_temperature","%|°C","double|double",84.6|2.061
```

## Get metadata of one sensor

```
http://montblanc.slf.ch:22002/ws/api/sensors/wannengrat_wan7?latestValues=true&format=json
```