### Ubuntu guide

> This commands were tested on Ubuntu 16.04. However, as well as in Fedora,
> it's easy to find instructions for any version by googling it.
>
> If you have any question, just contact me.
> > @aaamourao

#### **MySQL**
##### 1. Update your system
```
sudo apt update
sudo apt upgrade
```
##### 2. Install binary
```
sudo apt install mysql-server mysql-client
```
> Important: Don't forget to copy the root generated password!

##### 3. Change root password
Run mysql
```
mysql -u root -p
```
and then type the following command on mysql terminal replacing < password > for your new mysql's root password
```
mysql> alter user 'root'@'localhost' identified by '<password>';
```
##### 5. Install MySQL developer libraries
```
sudo apt-get install libmysqlclient-dev
```
#### **Virtualenv**
Install Virtualenv using **pip**
```
pip install virtualenv
```
#### **P7zip**
```
sudo apt-get install p7zip-full
```
#### **Missing instructions**
* Install libxml2-dev
* Install libxslt-dev

### You're ready
Now you have all software requirements installed on your system. The other python libraries used on the project are only installed on your virtual environment.
