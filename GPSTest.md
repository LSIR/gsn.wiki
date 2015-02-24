##GPS Test Wrapper (_gps-test_)

This wrapper is used only for generating random data representing a moving object. In order to test the system together, in addition to location values, this wrapper also produces some random numbers as the sensor readings and a binary field (which contains a picture file specified in the initialization parameters).

Parameters:
* _rate_ is the interval between each random generate location.
* _picture_ is the path to a png or jpeg file which contains a picture.

The output of the wrapper has 5 fields:
* _latitude_: a moving object's latitude.
* _longitude_: a moving object's longitude.
* _temperature_: a double value representing the reading of a virtual temperature sensor on the moving object.
* _light_: a double value representing the reading of a virtual light sensor on the moving object.
* _camera_: a binary value representing the reading of a virtual camera sensor on the moving object.

```xml
<output-structure>
  <field name="latitude" type="double">tested description - Field Latitude</field>
  <field name="longitude" type="double" />
  <field name="temperature" type="double" />
  <field name="light" type="double" />
  <field name="camera" type="binary:image/jpeg" />
</output-structure>
....
<address wrapper="gps-test">
  <predicate key="rate">1000</predicate>
  <predicate key="picture">images/coin.jpeg</predicate>
</address>
<query>select latitude,longitude,temperature,light,camera from wrapper</query>
```