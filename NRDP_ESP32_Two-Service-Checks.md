# NRDP_ESP32_Two Service Checks

***

## NRDP_ESP32_Two Service Checks
Total Count: 9 (Includes HostCheck)
![NagiosXIServiceChecks](https://github.com/SNapier/NRDP_ESP32_Two/blob/master/docs/two_nagios_hostServices.PNG)

## Evaluated Service Checks
A Service Check that compares a DHT11 sensor value to a threshold setting a defined service state for NagiosXI.
**Possible NagiosXI Service States:**
* "0" = "OK"
* "1" = "WARNING"
* "2" = "CRITICAL"
* "3" = "UNKNOWN"


## Metric Service Checks
A Service Check that returns a DHT11 sensor value without evaluating the value including performace data for analysis and graphing of the history. 
A state of "0" is always returned by the Service Check to NagiosXI.
**Possible NagiosXI Service States:**
* "0" = "OK"
* "1" = "WARNING"
* "2" = "CRITICAL"
* "3" = "UNKNOWN"
 