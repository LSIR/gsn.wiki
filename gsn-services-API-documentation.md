# Oauth2 

| Method | Endpoint | Payload | Description |
|--------|----------|---------|-------------|
|POST    |/oauth2/token| grant_type, redirect_uri, client_id, client_secret | see [[https://oauth.net/2/]] for all details about the various grant types. Gsn-services supports client_credentials, password and authorization_code. |
|GET |  /api/user   |         | Returns some infos about the user currently connected |
|POST | /api/sensors/download  |     | Not implemented yet. |
|GET  | /api/sensors 		|format, latestValues, timeFormat  | get the list of all available sensors and optionaly their latest values |       
|GET  | /api/sensors/search         |  |    
|GET  | /api/sensors/:sensorid/data    |  |
|POST | /api/sensors/:sensorid/data    |  |
|GET  | /api/sensors/:sensorid    |  |
|GET  | /api/sensors/:sensorid/field/:fieldid |  |         
|GET  | /api/sensors/:sensorid/field/:fieldid/process |  | 
|GET  | /api/sensors/:sensorid/grid   |  |
|GET  | /api/sensors/:sensorid/grid/timeseries |  |   
|GET  | /api/sensors/:sensorid/stream    |  |

