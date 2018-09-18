Release Checklist
1. pylint
2. clean
3. run tests
4. bump VERSION and version.py
5. git commit to master
6. git tag alerta release
7. push to pypi
8. cut github release https://github.com/alerta/alerta/releases
9. git tag alerta web release
10. cut github release https://github.com/alerta/angular-alerta-webui/releases
11. bump docker-alerta repo VERSION file
12. trigger docker build for new VERSION https://hub.docker.com/r/alerta/alerta-web/~/settings/automated-builds/
13. release notes on docs.alerta.io

Deploy Checklist
1. deploy to heroku to test
2. deploy to docker to test
