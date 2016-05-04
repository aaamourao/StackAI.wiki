### Fedora 22+

>The following instructions are specific for Fedora 22+ systems. The commands
> were tested on a **Fedora 23 x86_64** machine, but it's just a matter of replacing the names
> when necessary. For other versions of Fedora, it's just a matter of googling
> it, there are a lot of tutorials available.
>
> If you have any question, just contact me.
> > @aaamourao

#### **MySQL**

##### 1. Install repository
```
sudo dnf install https://dev.mysql.com/get/mysql57-community-release-fc23-7.noarch.rpm
```
##### 2. Install MySQL (or update, if you have an early version installed)
```
sudo dnf install mysql-community-server
```
##### 3. Start MySQL server and autostart on boot
```
sudo systemctl start mysqld.service
sudo systemctl enable mysqld.service
```
##### 4. Get generated root password
```
grep 'A temporary password is generated for root@localhost' /var/log/mysqld.log |tail -1
```
and modify it
```
mysql -u root -p
```
Type your password and then type the following command replacing << password >> for your new root password on MySQL terminal
```
mysql> alter user 'root'@'localhost' identified by '<password>';
```
##### 5. Install mysql developer library
It's required install mysql-devel library
```
sudo dnf install mysql-devel
```
#### Virtualenv

It's just a matter of installing it
```
sudo dnf install python-virtualenv-12.0.7-2.fc23.noarch
```
#### P7zip
The same than Virtualenv
```
sudo dnf install p7zip-15.09-9.fc23.x86_64
```
#### Libxml2-devel
```
sudo dnf install libxml2-devel.x86_64
```
#### Libxslt-devel
```
sudo dnf install libxslt-devel.x86_64
```
### You're ready
Now you have all software requirements installed on your system. The other python libraries used on the project are only installed on your virtual environment.
