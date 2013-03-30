# Install Steps

pymongo >= 2.4.2

```bash
$ sudo yum install gcc python-devel
```

1. Install RabbitMQ
```
> rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-7.noarch.rpm
> yum install erlang
> wget http://www.rabbitmq.com/releases/rabbitmq-server/v2.8.6/rabbitmq-server-2.8.6-1.noarch.rpm
> rpm --import http://www.rabbitmq.com/rabbitmq-signing-key-public.asc
> yum install rabbitmq-server-2.8.6-1.noarch.rpm
> rabbitmq-plugins enable rabbitmq_stomp
> rabbitmq-plugins enable rabbitmq_management
> chkconfig rabbitmq-server on
> service rabbitmq-server start
> rabbitmqctl status
> http://server-name:55672/mgmt/
> /var/log/rabbitmq file
> test connection
$ nc localhost 61613
  CONNECT

  ^@
```

2. Install Mongo
```
> yum install mongodb-server pymongo
> chkconfig mongod on
> mkdir -p /data/db
> service mongod start
```

## RedHat & CentOS

```bash
$ git clone https://github.com/guardian/alerta.git
$ sudo yum -y install python-argparse
$ sudo yum -y install python-setuptools
$ sudo python setup.py install
$ yum install python-pip
$ http_proxy=proxy:3128 sudo /usr/bin/pip-python install -r requirements.txt

$ wget http://guest:guest@localhost:55672/cli/rabbitmqadmin && chmod +x rabbitmqadmin
$ ./rabbitmqadmin declare exchange name=alerts type=fanout
```