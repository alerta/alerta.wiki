# External Notifications

Alerta publishes alerts to a "notification" topic and a "logger" queue. There are several components that listen for alerts on the topic and one specific component that pulls messages off the queue.

1. mailer
2. IRCbot
3. logger

Alerts can be easily be forwarded from other element managers or monitoring tools. Proof of concept integrations with tools such as Nagios and HP Operations Manager have been successful.
