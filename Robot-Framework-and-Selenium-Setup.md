(Tested on CentOS 7.0) 
 
This page describes the procedure to build up the test framework of genomics-workspace.

* [Install Jenkins](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#install-jenkins)
* [Install Robot Framework and Selenium2library](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#install-robot-framework-and-selenium2library)
* [Install browser and Xvfb](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#install-browser-and-xvfb)
* [Jenkins configuration](/NAL-i5K/genomics-workspace/wiki/Robot-Framework-and-Selenium-Setup#jenkins-configuration)

## Install Jenkins

Reference https://jenkins.io/download/

```
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins
```

## Install Robot Framework and Selenium2library
* Install robotframework, selenium2library: 
```
pip install robotframework robotframework-selenium2library
```   
## Install browser and Xvfb
* Install Chrome

Reference <http://www.tecmint.com/install-google-chrome-on-redhat-centos-fedora-linux/>

Create a new repo(named 'google.repo') under /etc/yum.repos.d/
```bash
[google64]
name=Google - x86_64
baseurl=http://dl.google.com/linux/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
```

Install Chrome and download chromedriver
```bash
# Install chome
yum  install  google-chrome-stable
# Download chromedriver
https://sites.google.com/a/chromium.org/chromedriver/downloads
export PATH=PATH:/chromedriver_dir/
```

* Install Firefox

Reference <http://www.tecmint.com/install-firefox-in-linux/>

Install Firefox and download geckodriver
```bash
# install firefox
yum install firefox
# Download geckodriver
https://github.com/mozilla/geckodriver/releases
export PATH=PATH:/geckodriver_dir/
```

* Install and Configure Xvfb 

Reference <http://laurent.bristiel.com/robot-framework-selenium-and-xvfb/>

```
#install Vxfb
yum install xorg-x11-server-Xvfb
#start Xvfb
Xvfb :<screen_number> -screen 0 800x600x16
```

Set Xvfb as a service

Under systemd you create /etc/systemd/system/xvfb.service
```bash
[Unit]
Description=X Virtual Frame Buffer Service
After=network.target

[Service] 
ExecStart=/usr/bin/Xvfb :<screen_number>-screen 0 1024x768x24

[Install]
WantedBy=multi-user.target
```

Start Service.
```
sudo systemctl enable /etc/systemd/system/xvfb.service
sudo systemctl start xvfb 
```

Add new environment variable in .bash_profile
```bash
export DISPLAY=:<screen_number>
export BROWSER_PATH=/browers_dir/
PATH=$PATH:$BROWSER_PATH
```

## Jenkins configuration

Reference https://www.tutorialspoint.com/jenkins/jenkins_managing_plugins.htm

1. Install plugin
```
Menu => Manage Jenkins => Manage Plugins => install 'Robot Framework plugin'
```

2. Create new task 
```
Menu => New Item => Freestyle project
```

3. Set task
```bash
Build => Execute shell

#execute this script
export DISPLAY=:<screen_number>
robot /test_script_dir/

```
Build Triggers => Build periodically

Reference https://en.wikipedia.org/wiki/Cron#CRON_expression
```bash
# everyday AM 2:30
30 2 * * *
```
