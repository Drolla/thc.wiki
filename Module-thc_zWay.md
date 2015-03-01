
# z-Way/Razberry interface


## Setup, configuration and initialization



***
### Proc: thc_zWay::Init

Initializes the z-Way/Razberry interface. Init waits first until the
z-Way server is accessible, and loads then the THC extension to z-Way's
JavaScript interpreter.
Init needs to be called before any z-Way devices are declared.



##### Parameters


|Parameters|Description|
|--:|---|
|URL|Full qualified URL to access the z-Way server. The provided URL|needs to be composed by the 'http://' prefix, the IP address aswell as the port.


##### Returns

\-



##### Examples


     thc_zWay::Init "http://192.168.1.21:8083"



##### See also

\<z-Way device definitions>



## z-Way JavaScript extension

JavaScript z-Way extension used by THC. The thc_zWay module loads loads
an extension to the z-Way server which provides additional functions
accessible via the z-Way HTTP interface.
