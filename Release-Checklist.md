Release Checklist
1. pylint
2. clean
3. run tests
4. bump VERSION and version.py
5. git commit to master
6. git tag release
7. push to pypi
8. cut github release https://github.com/alerta/alerta/releases
9. update docker https://hub.docker.com/r/alerta/alerta-web/~/settings/automated-builds/
10. release notes on docs.alerta.io

11. deploy to heroku to test
12. deploy to openshift to test