# Master

## plugins

* https://wiki.jenkins.io/display/JENKINS/Copy+Artifact+Plugin
* https://wiki.jenkins.io/display/JENKINS/Git+Plugin
* https://wiki.jenkins.io/display/JENKINS/JUnit+Plugin
* https://wiki.jenkins.io/display/JENKINS/Parameterized+Trigger+Plugin
* https://wiki.jenkins.io/display/JENKINS/Warnings+Plugin

# Slave

## packages

* sudo
* expect

/usr/local/etc/sudoers.d/jenkins
```
jenkins ALL=(ALL) NOPASSWD: ALL
```
(this is **not** good, but acceptable for the slaves in a limitation environment)

# Jobs
Refer https://github.com/cadets/cadets-ci/tree/master/jjb

# Reference

* https://wiki.freebsd.org/Jenkins/Setup