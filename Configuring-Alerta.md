### Common Command-line Options
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>--config</code></td><td>Global configuration file</td><td><code>/etc/alerta/alerta.conf</code></td></tr>
    <tr><td><code>--version</code></td><td>Show version</td><td><code>unknown</td></tr>
    <tr><td><code>--debug</code></td><td></td><td><code>False</code></td></tr>
    <tr><td><code>--verbose</code></td><td></td><td><code>False</code></td></tr>
    <tr><td><code>--log-dir</code></td><td></td><td><code>/var/log/alerta</code></td></tr>
    <tr><td><code>--log-file</code></td><td></td><td><code>[prog].log</code></td></tr>
    <tr><td><code>--pid-dir</code></td><td></td><td><code>/var/run/alerta</code></td></tr>
    <tr><td><code>--use-syslog</code></td><td></td><td><code>True</code></td></tr>
    <tr><td><code>--use-stderr</code></td><td></td><td><code>False</code></td></tr>
    <tr><td><code>--foreground</code></td><td></td><td><code>False</code></td></tr>
    <tr><td><code>--show-settings</code></td><td></td><td><code>False</code></td></tr>
  </tbody>
</table>

### System Configuration File Options
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>timezone</code></td><td>Timezone used for presenting dates/times</td><td>Europe/London</td></tr>
    <tr><td><code>api_host</code></td><td>API server hostname</td><td><code>localhost</code></td></tr>
    <tr><td><code>api_port</code></td><td>API server port</td><td><code>8000</code></td></tr>
    <tr><td><code>api_endpoint</code></td><td>API endpoint path</td><td><code>/alerta/api/v2</code></td></tr>
    <tr><td><code>dashboard_dir</code></td><td>desc</td><code>/dashboard</code><td>def</td></tr>
    <tr><td><code>http_proxy</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>https_proxy</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>server_threads</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>alert_timeout</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>yaml_config</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>parser_dir</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>loop_every</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>token_limit</code></td><td>desc</td><code></code><td>def</td></tr>
    <tr><td><code>token_rate</code></td><td>desc</td><code></code><td>def</td></tr>
  </tbody>
</table>

### Mongo Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>mongo_host</code></td><td>Mongo server hostname</td><td><code>localhost</code></td></tr>
    <tr><td><code>mongo_port</code></td><td>Mongo server port</td><td><code>27017</code></td></tr>
    <tr><td><code>mongo_db</code></td><td>Mongo database</td><td><code>monitoring</code></td></tr>
    <tr><td><code>mongo_collection</code></td><td>Mongo collection</td><td><code>alerts</code></td></tr>
  </tbody>
</table>

### STOMP Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>stomp_host</code></td><td>desc</td><td>def</td></tr>
    <tr><td><code>stomp_port</code></td><td>desc</td><td>def</td></tr>
  </tbody>
</table>

### Queue Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>inbound_queue</code></td><td>desc</td><td>def</td></tr>
    <tr><td><code>outbound_queue</code></td><td>desc</td><td>def</td></tr>
    <tr><td><code>outbound_topic</code></td><td>desc</td><td>def</td></tr>
    <tr><td><code>forward_duplicate</code></td><td>desc</td><td><code>False</code></td></tr>
  </tbody>
</table>

### RabbitMQ Configuration File Options (RESERVED FOR FUTURE USE - SEE STOMP INSTEAD)
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>rabbit_host</code></td><td>desc</td><td><code>localhost</code></td></tr>
    <tr><td><code>rabbit_port</code></td><td>desc</td><td><code>5672</code></td></tr>
    <tr><td><code>rabbit_use_ssl</code></td><td>desc</td><td><code>False</code></td></tr>
    <tr><td><code>rabbit_userid</code></td><td>desc</td><td><code>guest</code></td></tr>
    <tr><td><code>rabbit_password</code></td><td>desc</td><td><code>guest</code></td></tr>
    <tr><td><code>rabbit_virtual_host</code></td><td>desc</td><td><code>/</code></td></tr>
  </tbody>
</table>

### Syslog Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>syslog_udp_port</code></td><td>desc</td><td><code>514</code></td></tr>
    <tr><td><code>syslog_tcp_port</code></td><td>desc</td><td><code>514</code></td></tr>
    <tr><td><code>syslog_facility</code></td><td>desc</td><td><code>local7</code></td></tr>
  </tbody>
</table>

### Mail Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>smtp_host</code></td><td>desc</td><td><code>smtp</code></td></tr>
    <tr><td><code>smtp_port</code></td><td>desc</td><td><code>25</code></td></tr>
    <tr><td><code>mail_user</code></td><td>desc</td><td><code>alerta@guardian.co.uk</code></td></tr>
    <tr><td><code>mail_list</code></td><td>desc</td><td><code>websys@guardian.co.uk</code></td></tr>
  </tbody>
</table>

### IRC Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>irc_host</code></td><td>desc</td><td><code>irc.gudev.gnl</code></td></tr>
    <tr><td><code>irc_port</code></td><td>desc</td><td><code>6667</code></td></tr>
    <tr><td><code>irc_channel</code></td><td>desc</td><td><code>#alerts</code></td></tr>
    <tr><td><code>irc_user</code></td><td>desc</td><td><code>alerta</code></td></tr>
  </tbody>
</table>

### Ganglia API Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>ganglia_host</code></td><td>desc</td><td><code>ganglia</code></td></tr>
    <tr><td><code>ganglia_port</code></td><td>desc</td><td><code>8080</code></td></tr>
  </tbody>
</table>

### elasticsearch Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>es_host</code></td><td>desc</td><td><code>localhost</code></td></tr>
    <tr><td><code>es_port</code></td><td>desc</td><td><code>9200</code></td></tr>
    <tr><td><code>es_index</code></td><td>desc</td><td><code>alerta-%Y.%m.%d</code></td></tr>
  </tbody>
</table>

### SMS Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>aql_endpoint</code></td><td>desc</td><td><code>http://gw.aql.com/sms/sms_gw.php</code></td></tr>
    <tr><td><code>aql_username</code></td><td>desc</td><td><code>null</code></td></tr>
    <tr><td><code>aql_password</code></td><td>desc</td><td><code>null</code></td></tr>
    <tr><td><code>notify_wait</code></td><td>Number of seconds to wait for possible NORMAL alert before paging</td><td><code>300</code></td></tr>
  </tbody>
</table>

### Dynect Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>dynect_customer</code></td><td>Dynect customer name</td><td><code>theguardian</code></td></tr>
    <tr><td><code>dynect_username</code></td><td>Dynect username</td><td><code>null</code></td></tr>
    <tr><td><code>dynect_password</code></td><td>Dynect account password</td><td><code>null</code></td></tr>
  </tbody>
</table>

### AWS/EC2 Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>fog_file</code></td><td>AWS credentials in FOG format</td><td><code>/etc/fog/alerta.conf</code></td></tr>
    <tr><td><code>ec2_regions</code></td><td>EC2 regions</td><td><code>'eu-west-1', 'us-east-1'</code></td></tr>
  </tbody>
</table>

### Nagios Configuration File Options 
<table>
  <thead><th>Option</th><th>Description</th><th>Default</th></thead>
  <tbody>
    <tr><td><code>nagios_plugins</code></td><td>Nagios plug-in directory</td><td><code>/usr/lib64/nagios/plugins</code></td></tr>
  </tbody>
</table>