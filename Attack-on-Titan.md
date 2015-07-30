This Repo aims to replace higher priced hardware platform with lower cost solutions.

The software has the following capabilities at this point:

###Feature
-store and forward raw temperature reading event packets via rabbitmq
-store and forward dmtp event packets via rabbitmq
-configurable upstream reporting interval
-configurable aggregate function for temperature processing
-asynchronous data transmission

###Future Features
-completely asynchronous data transmission driven by rate of change of sensor measurable parameters
  -automagically synchronozing entities risk profiles from the server can allow for downstream monitoring and smarter use of the network
    -one a new entity reports in, the downstream object subscribes to changes with the server, when changes occur, risk profile is automagically reloaded
-
