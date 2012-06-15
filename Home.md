# Home

Alerta is distributed, scalable, extensible monitoring system that accepts alerts from any source and can forward alerts to any destination.

Alerta is written in python and has been open-sourced under the Apache Software Foundation License v2.0.

* [Quick Start](Quick-Start) - get going quickly with an example for EC2 deployment in under 10 minutes
* [Design Principles](Design-Principles) - overview of why alerta is the way it is
* [Alert Sources](Alert-Sources) - SNMP, Syslog, Nagios checks, Ganglia metrics, scripts and more
* [Message Bus](Alert-Message-Bus) - all alerts are published to a shared message bus, that way anything can listen for alerts
* [Alert Console](Alert-Console) - the 'at-a-glance' web-based GUI for alert visualisation
* [Simple Event Correlation](Simple-Event-Correlation) - how to get one alert to clear another alert
* [Alert Format](wiki/Alert-Format) - all components must understand the same JSON-encoded alert format
* [Alerta REST API](Alerta-REST-API) - the RESTful API can be used for submitting, updating and querying for alerts
* [FAQ](Alerta-FAQ) - ask a question or find an answer
* [Roadmap](Alerta-Roadmap) - what's missing and what's coming soon