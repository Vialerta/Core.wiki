#What is LAMP?
LAMP stack is a group of open source software used to get web servers up and running. The acronym stands for Linux, Apache, MySQL, and PHP. The data is stored in a MySQL database, and dynamic content is processed by PHP7.
The steps requires the user to have root privileges on your VPS. In this case... on Ubuntu Server.

***

## Step 1: Install Apache

Apache is a free open source software which runs over 50% of the world’s web servers.

To install apache, open terminal and type in these commands:

`sudo apt-get update`

so...

`sudo apt-get install apache2`

Ok... that's installed... Now let's test on your localhost address:
 [Access Your Local Host](http://localhost)

***


##Step 2: Install MySQL
MySQL is a really great database management system used for organizing and retrieving data.

To install MySQL, back on terminal and type in these commands:

`sudo apt-get install mysql-server libapache2-mod-auth-mysql php7.0-mysql`

During the installation, MySQL will ask you to set a root password. If you miss the chance to set the password while the program is installing, it is very easy to set the password later from within the MySQL shell.
Once you have installed MySQL, we should activate it with this command:

`sudo mysql_install_db`

***

## Step 3: Install PHP

PHP is an open source web scripting language that is widely use to build dynamic webpages.
To install PHP, open terminal and type in this command.

`sudo apt-get -y install php7.0 libapache2-mod-php7.0`
