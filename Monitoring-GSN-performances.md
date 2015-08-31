GSN exposes an interface for collecting statistics about its various internal parts. It can be accessed through the http interface at the address: http://localhost:22001/stat . It is represented in simple text, one metric per line, the name separated from its value by a white space.

The metrics naming scheme is the following:

```
gsn.<module>.<module_name>?.<submodule>?.<submodule_name>?.<property>.<parameters>*.<data_type>
```

* _module_: the main modules of GSN: core, vs (for the virtual sensors)
* _module_name_: In the case of vs, the virtual sensor name
* _submodule_: can be memory, cputime, input, output, error, anomaly,...
* _submodule_name_: in case of input, the input stream name and in case of anomaly, the anomaly type
* _property_: the measured property, specific to the module/submodule
* _parameters_: a list of parameters, used for splitting properties
* _data_type_: the type of data: gauge (just a value), counter (always incremented value, its derivative needs to be taken for graphs)

It can be integrated in various monitoring solutions, such as collectd or munin.