# Alerta RPM Build Steps

1. Update release notes - docs/RELEASE-NOTES.txt

2. tag version in git

    git tag -a v1.1.3 -m 'version 1.1.3'  
    git push --tags

3. create tar ball  

    cd ~/git  
    tar zcvf alerta-1.1.3.tar.gz --exclude=.git alerta

4. scp alerta-1.1.3.tar.gz el6gen01:~/rpmbuild/SOURCES  

5. bump version and comments in alerta.spec file & compile  

    rpmbuild -bb alerta.spec

6. copy to RPM repo on devguadm01  

    cp to /install_system/linux/yum-repo/local/el6/x86_64  
    chown root:root alerta-1.1.3-1.gu.noarch.rpm  
    createrepo .

7. run puppet agent on dev, gul3 and gutc  

    yum clean all  
    puppet agent -t -v