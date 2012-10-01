# Quick Start

**NOTE: THIS WILL BE REPLACED WITH A VAGRANT BOX**

## Example EC2 Deployment

1. Launch Amazon Linux AMI 2012.03 64-bit

2. ssh -i AmazonKey.pem ec2-user@ec2-176-34-214-94.eu-west-1.compute.amazonaws.com

3. Install ActiveMQ

`$ sudo vi /etc/yum.repos.d/puppetlabs.repo`

```
[puppetlabs]
name=Puppet Labs Packages
baseurl=http://yum.puppetlabs.com/el/6/products/x86_64
enabled=1
gpgcheck=1
gpgkey=http://yum.puppetlabs.com/RPM-GPG-KEY-puppetlabs
```

`$ wget http://yum.puppetlabs.com/el/6/dependencies/x86_64/tanukiwrapper-3.5.9-1.el6.x86_64.rpm`  
`$ wget http://yum.puppetlabs.com/el/6/dependencies/x86_64/activemq-5.5.0-1.el6.noarch.rpm`  
`$ sudo yum localinstall tanukiwrapper-3.5.9-1.el6.x86_64.rpm`  
`$ sudo yum localinstall activemq-5.5.0-1.el6.noarch.rpm`  

> replace default activemq.xml with standard activemq-stomp.xml

`$ vi /etc/activemq/activemq.xml`

`$ sudo service activemq start`  
`$ sudo service activemq status`

4. Install Mongo

`$ sudo vi /etc/yum.repos.d/10gen.repo`

```
[10gen]
name=10gen Repository
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64
gpgcheck=0
```

`$ sudo yum install mongo-10gen mongo-10gen-server`  
`$ sudo service mongod start`  
`$ sudo service mongod status`

5. Install Python modules (pymongo, PyYAML, stomppy, pytz)

`$ wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-6.noarch.rpm`  
`$ yum localinstall epel-release-6-6.noarch.rpm`

`$ yum install pymongo PyYAML pytz stomppy` 

6. install elasticsearch

`$ http://www.elasticsearch.org/tutorials/2010/07/01/setting-up-elasticsearch.html`

`$ wget https://github.com/downloads/elasticsearch/elasticsearch/elasticsearch-0.19.3.tar.gz`  
`$ tar zxvf elasticsearch-0.19.3.tar.gz`  
`$ mv elasticsearch-0.19.3 /opt`  
`$ ln -s elasticsearch-0.19.3/ elasticsearch`  
`$ ./elasticsearch/bin/elasticsearch`

7. install Alerta

`$ yum install git`  
`$ git clone git://github.com/guardian/alerta.git`

`$ mkdir /var/log/alerta`  
`$ mkdir /var/run/alerta`  
`$ cp /opt/alerta/etc/init.d/alert* /etc/init.d`  
`$ service alerta start`

6. Install web server

`$ yum install httpd`  
`$  vi /etc/httpd/conf.d/alerta`

```
RewriteEngine On
RewriteRule ^/alerta/api/v1/alerts/alert.json$ /alerta/api/v1/alert-api.py?%{QUERY_STRING} [L]
RewriteRule ^/alerta/api/v1/alerts/alert/(.*)$ /alerta/api/v1/alert-dbapi.py?id=$1 [L]
RewriteRule ^/alerta/api/v1/alerts$ /alerta/api/v1/alert-dbapi.py?%{QUERY_STRING} [L]
RewriteRule ^/alerta/management /alerta/api/v1/alert-mgmt.py [L]

DocumentRoot /var/www/html
ErrorLog logs/alerta-error.log
CustomLog logs/alerta-access.log common

<Directory "/var/www/html/alerta/api">
    Options FollowSymLinks
    Options +ExecCGI
    AddHandler cgi-script .py
</Directory>
```

`$  service httpd start`  

`$ ln -s /opt/alerta/htdocs/ /var/www/html/alerta`  
`$ chgrp apache /var/log/alerta`  
`$ chmod 775 /var/log/alerta`

7. edit service group to allow 80/tcp


### ISSUES

* activemq.xml paths were wrong
* http/s proxy was wrong for urlmon
* gmetric doesn't take group
* urlmon rtt=-1???
* alert-aws
* alert-snmptrap
* alert dashboard

### TODO

1. install Kibana












