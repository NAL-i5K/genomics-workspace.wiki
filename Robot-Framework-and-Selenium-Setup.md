(Tested on CentOS 7.0) 
 
This page describes the procedure to build up the test framework of genomics-workspace.

* [Install Jenkins](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#install-jenkins)
* [Install Robot Framework and Selenium2library](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#install-robot-framework-and-selenium2library)
* [Install browsers and Xvfb](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#install-browsers-and-xvfb)
* [Jenkins configuration](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#jenkins-configuration)

## Install Jenkins

## Install Robot Framework and Selenium2library
* Install robotframework, selenium2library: 
```
pip install robotframework robotframework-selenium2library
```   
## Install browsers and Xvfb
* Install Chrome
Reference <http://www.tecmint.com/install-google-chrome-on-redhat-centos-fedora-linux/>

```bash
vim  /etc/yum.repos.d/google.repo

[google64]
name=Google - x86_64
baseurl=http://dl.google.com/linux/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub

yum  install  google-chrome-stable

# Download chromedriver
https://sites.google.com/a/chromium.org/chromedriver/downloads
export PATH=PATH:/dir/chromedriver
```

* Install Firefox
Reference <http://www.tecmint.com/install-firefox-in-linux/>
```bash
# install stable version
yum install firefox

# Download geckodriver
https://github.com/mozilla/geckodriver/releases
export PATH=PATH:/dir/geckodriver
```

* Install and Configure Xvfb 
Reference <http://laurent.bristiel.com/robot-framework-selenium-and-xvfb/>
```
yum install xorg-x11-server-Xvfb

```

## Jenkins configuration