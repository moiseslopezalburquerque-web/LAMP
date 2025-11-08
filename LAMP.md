first we install the virtual machine where all the services will be:
we choose the ISO image we want for the machine, in this case ubuntu server 24.04 LTS version.

![](imagenes_web/Pasted%20image%2020251108182630.png)

we choose the number of CPUs and the amount of memory (RAM):

![](imagenes_web/Pasted%20image%2020251108182811.png)

the virtual machine's space:

![](imagenes_web/Pasted%20image%2020251108182825.png)

the remaining machine setup: 

![](imagenes_web/Pasted%20image%2020251108182840.png)


once we have started the machine we will have to decide we will have to configure the different parameters such as first deciding the keyboard language the type of installation in this case the default ubuntu server if we want to use a proxy the partition configuration:

![](imagenes_web/Pasted%20image%2020251108182856.png)

also the machine specifications the username and machine name

![](imagenes_web/Pasted%20image%2020251108182910.png)

interesting options like installing ssh.

![](imagenes_web/Pasted%20image%2020251108182921.png)

first thing before starting any installation we need to update everything
```bash
apt update
apt upgrade
```
once we have the machine updated we can start installing things:
```bash
sudo apt install apache2 -y
```
and we have to enable the service:
```bash
sudo systemctl enable apache2
```
to check that it is working we can check it in two forms:
```bash
sudo systemctl status apache2
```

![](imagenes_web/Pasted%20image%2020251108182931.png)

the other way is in the browser put the machine's ip example:
 http://192.168.122.117
it has to show this in the browser:

![](imagenes_web/Pasted%20image%2020251108182943.png)

once we have apache we need to install MySQL:
```bash
sudo apt install mysql-server -y
```
the service is already active when we install it but we can check it to make sure:
```bash
sudo systemctl status mysql
```

![](imagenes_web/Pasted%20image%2020251108182955.png)

to make the database secure we need to run the following command:
```bash
sudo mysql_secure_installation
```
example of secure configuration:

![](imagenes_web/Pasted%20image%2020251108183007.png)

to create 2 users in the database first we create the database in which we want the users to have access.
```mysql
sudo mysql
CREATE DATABASE prueba CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
User creation:
```
CREATE USER 'user1'@'%' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON prueba.* TO 'user1';
FLUSH PRIVILEGES;

CREATE USER 'user2'@'%' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON prueba.* TO 'user2';
FLUSH PRIVILEGES;
```
Installation of the apache2 service:
```bash
sudo apt install apache2 -y
```
we activate the service:
```bash
sudo systemctl enable apache2
sudo systemctl status apache2
```

![](imagenes_web/Pasted%20image%2020251108183017.png)

test php  important to run the command in /var/www/html:

![](imagenes_web/Pasted%20image%2020251108192129.png)

```bash
 echo '<?php phpinfo(); ?>' >> info.php
```
http://192.168.122.117/info.php
if everything has been created correctly result of the example:

![](imagenes_web/Pasted%20image%2020251108183027.png)
