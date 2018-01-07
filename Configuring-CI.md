Current setup

# Things to install on Linux host:

* Jenkins, Install CMake plugin, Install Github integration plugin, Install msbuild plugin 

* Virtualbox
* Cmake

# Windows VM setup:

* Install Java JRE (Jenkins slave crashed with JDK, not sure why), 
* Install .net framework 4.5, 

* cygwin (during cygwin installation, from "archive" install "unzip", "xz", "zip", from "net" install "openssh", "openssl")

modify C:\cygwin.bat to be

***
@echo off

C:
chdir C:\cygwin\bin
set CYGWIN=binmode ntsec
bash --login -i

*** 

run "ssh-host-config"

***
Query: Should privilege separation be used? <yes/no>: yes
Query: New local account 'sshd'? <yes/no>: yes
Query: Do you want to install sshd as a service?
Query: <Say "no" if it is already installed as a service> <yes/no>: yes
Query: Enter the value of CYGWIN for the deamon: [] binmode ntsec
Query: Do you want to use a different name? (yes/no) yes/no

Query: Create new privileged user account 'cyg_server'? (yes/no) yes
Query: Please enter the password:
Query: Renter:
Query: Enter the new user name: cyg_server1
Query: Reenter: cyg_server1
Query: Create new privileged user account 'cyg_server1'? (yes/no) yes
Query: Please enter the password:
Query: Reenter:

***
/bin/mkpasswd -l –u lukas >> /etc/passwd 
***

## Turn off windows firewall

* Install visual studio 2017
* Install git 
* Install CMake

* In VM network settings use "NAT", and open port woth "ssh,tcp,,3022,,22"