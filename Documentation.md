You will find here all sorts of useful documentation, but bear in mind that the documentation effort has started recently. Please come back often, this section will be regularly updated. 

## Basics
* The [book of GSN](https://github.com/LSIR/gsn/blob/documentations/book-of-gsn/main.pdf?raw=true) (For understanding the fundamentals of GSN) 
* A syntax reference for the [virtual sensor xml description file](https://github.com/LSIR/gsn/blob/documentations/book-of-gsn/chapters/ch-quickref/figures/vs-quick-ref.pdf?raw=true)
* A reference on how to [PUSH data out of GSN](https://github.com/LSIR/gsn/blob/documentations/misc/gsn-datadistribution.pdf?raw=true); 
   * Addendum: an example on how to [push to mobile phones](push service), using the dedicated push service 
* [[Step-by-step installation]] of GSN on a Linux host (Ubuntu 12.04 LTS)

## Accessing data
* A reference for the [standard GSN Web Service](https://github.com/LSIR/gsn/blob/documentations/misc/gsn-webservice-api.pdf?raw=true); also see how to [[enable the web service]]
* [[GSN REST Interface]]
* Server Side [[Web Interface]]

## Wrappers
### Core Wrappers Of GSN

| Wrapper Name          | Wrapper Id |	Remarks |
| --------------------- | ---------- | -------- |
| LocalWrapperV2 	 | local |  	
| RemoteWrapperV2 	 | remote-rest 	 | Restful Streaming | 
| RemoteWrapperPushV2  | 	remote 	 | Push-based Streaming | 
| TinyOS  | 	tinyos-mig 	 |  | 
| CSV-Wrapper  | 	csv | 	 | 
| Memory-Usage |  	memory-usage 	 |  | 
| system-time 	| system-time 	 |  | 

### Optional Wrappers
| Wrapper Name          | Wrapper Id |	Remarks |
| --------------------- | ---------- | -------- |		
| Direct Remote Push | 	remote-direct | 	Stateless Push for sporadically connected sensors | 
| HTTP-Get | 	http-get 	 | 
| Serial 	| serial 	 | 
| UDP | 	udp | 	 | 
| USB-Cam | 	usb-cam 	|  | 
| RSS-Feed | 	rss | 	 | 
| MultiFormat | 	multiformat | 	Custom protocol analyzing | 
| GPSTest | 	gps-test | | 	
| Swisspegel | 	swisspegel	| | 
| STSPiezometer 	| stspiezometer	| | 
| Replay | 	replay | 	The new local and remote wrappers have the replay built in.| 
| Toa5? | 	toa5 	| 
| Grid data wrapper | 	grid | 	Grid data wrapper| 
| Image file wrapper | 	imagefile | 	Image file wrapper | 

* Wrapper's life cycle (useful if you want to write a new wrapper for GSN) is described here.
* An introduction on how to write a new wrapper
* template-wrapper (Template Wrapper) 

## Advanced topics
* [[Client side processing]]
