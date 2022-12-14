what are the dependencies of channel handshake signals?  

we need to follow these dependency rules to avoid deadlock and dataloss  

we are having 2 handshake signals **VALID** and **READY** in all 5 channels. Their dependencies are  
* Source **VALID** signal must not dependent on destination **READY** signal.  
* Destination **READY** signal can wait for source **VALID** signal.  

* Both `**VALID** before **READY**` and `**READY** before **VALID**` are accepted but `**READY** before **VALID**` is more efficient way.  

Addition to this we are having 3 more types of dependencies. They are  
* Read transaction dependency.  
* Write transaction dependency.  
* Write response dependency.  

## Read transaction dependency  
In this transaction source is slave and destination is master.  
* source is responsible for signals **ARREADY** and **RVALID**.  
* destination is responsible for signals **ARVALID** and **RREADY**.  

-> master can assert **ARVALID** before slave asserts **ARREADY**.  
-> slave can assert **ARREADY** before/after master asserts **ARVALID**.  
-> slave can only assert **RVALID** after both **ARVALID** and **ARREADY** are asserted.  
-> master can assert **RREADY** before/after slave asserts **RVALID**.  

## Write transaction dependency  
In this transaction source is master and destination is slave.  
* source is responsible for signals **AWVALID**, **WVALID** and **BREADY**.  
* destination is responsible for signals **AWREADY**, **WREADY** and **BVALID**.  

-> master can assert **AWVALID** and **WVALID** before slave asserts **ARREADY** and **RREADY**.  
-> slave can assert **AWREADY** and **WREADY** before/after master asserts **AWVALID** or **WVALID** or both.  
-> slave can only assert **BVALID** after all **WVALID**, **WREADY** are asserted.  
-> also **BVALID** depends on **WLAST** to be send by the master to slave at the end of all write data to indicate this is the last data send by the master so a salve can generate **BRESP** response signal to indicate data received successfully.  
-> slave can assert **BVALID** before master asserts **BREADY**.  
-> master can assert **BREADY** before/after slave asserts **BVALID**.  

## Write response dependency  
In this transaction source is master and destination is slave.  
* source is responsible for signals **AWVALID**, **WVALID** and **BREADY**.  
* destination is responsible for signals **AWREADY**, **WREADY** and **BVALID**.  

This dependency is similar to Write transaction dependency but only **BVALID** signal depends on extra signal like,
-> slave can only assert **BVALID** after all **AWVALID**, **AWREADY**, **WVALID**, **WREADY** and **WLAST** are asserted.  

These are the dependencies that all 5 channels to follow to reduce the effect of deadlock and data loss.