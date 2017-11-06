# placeholder

SNMP works on port 161 UDP, operates in the application layer.
Traps and InformRequests work on port 162.
Trap- when the information is sent to the server without a query. For example: a machine is down. 
InformRequests - Since UDP doesn't confirm that a packet is sent back then this is where informrequest comes in. It fixes this by sending back an aknowledgement receipt.
#Version overview

# SNMP v1
