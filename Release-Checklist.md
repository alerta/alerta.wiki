# Release Checklist

## Release steps for API and CLI
1. pylint / mypy
2. clean
3. run tests
4. bump VERSION and version.py
5. git commit to master
6. git tag alerta release
7. push to pypi
8. cut github release
https://github.com/alerta/alerta/releases
https://github.com/alerta/alerta/python-alerta-client

## Release steps for web UI
1. git tag alerta web release
2. cut github release
https://github.com/alerta/angular-alerta-webui/releases
3. deploy to Heroku public API
4. deploy to AWS S3

# Release steps for deployments
1. deploy to Heroku public API
2. bump docker-alerta repo VERSION file
https://github.com/alerta/docker-alerta/releases
3. trigger docker build for new VERSION https://cloud.docker.com/u/alerta/repository/docker/alerta/alerta-web

## Documentation
1. Release notes in each github repo
2. release notes on docs.alerta.io
3. update docs.alerta.io
4. mention new release on Gitter
5. update alerta.io landing page

## Help

To tag a release run:
```
$ git tag -a v6.3.1 -m 'version 6.3.1'
$ git push --tags
```
or use the `make` shortcut:
```
$ make tag
```