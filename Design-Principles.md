# Design Principles

### PUSH not pull
The alerter *WILL NOT* use a central polling mechanism for alert collection (aka nagios, zabbix). 

### Decouple alert generation from collection and presentation 

Alerts CAN be gathered by individual components for each alert type however these components do not send alerts directly to the monitoring server but instead publish the results onto a message queue that the monitoring server(s) subscribes to. This allows us to scale alert generation horizontally

### Zero conf

Low admin overhead can be achieved by designing the presentation layer so that it requires little, if any, configuration. The console should easily accept alerts from different sources. As long as the alerts being sent conform to the alert standard and use well-known environment and service categories the alerts should appear automatically.

### Alert status & repeats

All alerts should have a corresponding `Clear` or `Normal` state so that non-normal alerts can be automatically cleared down by the system. An alert is uniquely identified by the combination of the resource and event name. A resource must be fully qualified meaning that it includes (at least) the environment and service id. eg. `prod.soulmates.soulmates-api_eu-west-1.i-ou3oiu`  
Where an alert cannot send a corresponding clear an alert timeout can be defined or a default timeout will be applied.  
Alerts are resent if they are still active which means if all data is lost after a certain amount of time (eg. 2 hours?) you are back to where you were. This will be generally true, however, for some alert sources this isn't possible eg. SNMP traps, log errors (if we decide to monitor logs)

### Shared nothing

Monitoring systems should be as resilient as possible which means that they should rely on as few external systems as possilbe. ie. no NFS, no shared databases, mgmt LANs etc.
