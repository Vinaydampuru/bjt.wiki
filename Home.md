what are the dependencies of channel handshake signals?  

we need to follow the dependency rules  

we are having 2 handshake signals **VALID** and **READY** in all 5 channels.  
* **VALID** signal is not dependent on **READY** signal.
* **READY** signal will wait for **VALID** signal.