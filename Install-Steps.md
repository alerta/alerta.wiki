# Install Steps

pymongo >= 2.4.2

```bash
$ sudo yum install gcc python-devel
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