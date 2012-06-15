
1. alert format
2. REST API calls (GET, PUT, POST, DELETE)
3. queues and topics
4. short-term history (embedded document)
5. long-term history (elasticsearch)
6. simple event correlation
7. complex event correlation (TBC)
8. other alert inputs/outputs

Alerta monitoring system and console comprises four parts:
1. alert sources (ie. publishers to the message bus)
2. alerta / MongoDB back-end and API (ie. persistence and query)
3. alert destinations (ie. subscribers to the message bus)
4. alert console and novel visualation methods (eg. widget, treemap, mobile)

Alerta accepts events from many sources. Some of these are industry standard formats and protocols, others are bespoke sources developed specifically to interface with Alerta. All use the standard alert format and message bus for sending alerts to the cental alert processer.

Alert sources include:
1. SNMP traps (v1 and v2)
2. Syslog (BSD-style and IETF formats)
3. Nagios check API
4. Ganglia bespoke integration
5. Alerta CLI
6. RESTful API
7. URL monitor
8. Amazon EC2 status API

The Alerta server deamon pulls alerts off the "alert" queue, timestamps them, and pu

There are several ways to view and/or query the active and historical alerts database:
1. Alert console (web based)
2. Alert treemap (web based)
3. Alert widgets (TBC)
4. Alert archive via elasticsearch
5. Alert query CLI tool (terminal based) uses pymongo Python bindings
6. Alert RESTful API
7. Mobile alert status (TBC)

** All the UI's use the RESTful API so we know the API works.

Alerta publishes alerts to a "notification" topic and a "logger" queue. There are several components that listen for alerts on the topic and one specific component that pulls messages off the queue.

1. mailer
2. IRCbot
3. logger

Alerts can be easily be forwarded from other element managers or monitoring tools. Proof of concept integrations with tools such as Nagios and HP Operations Manager have been successful.
** Make scripts & code available in 'examples/integrations' **


