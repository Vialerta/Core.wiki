##What is LAMP?
LAMP stack is a group of open source software used to get web servers up and running. The acronym stands for Linux, Apache, MySQL, and PHP. 
The steps requires the user to have root privileges on your VPS. In this case... on Ubuntu Server.

***

### Step 1: Install Apache

Apache is a free open source software which runs over 50% of the world’s web servers.

To install apache, open terminal and type in these commands:

`sudo apt-get update`

so...

`sudo apt-get install apache2`

Ok... that's installed... Now let's test on your localhost address:
 [Access Your Local Host](http://localhost)

***


###Step 2: Install MySQL
MySQL is a really great database management system used for organizing and retrieving data.

To install MySQL, back on terminal and type in these commands:

`sudo apt-get install mysql-server libapache2-mod-auth-mysql php7.0-mysql`

This should install PHP without any problems. We'll test this in a moment.
In most cases, we'll want to modify the way that Apache serves files when a directory is requested. Currently, if a user requests a directory from the server, Apache will first look for a file called index.html. We want to tell our web server to prefer PHP files, so we'll make Apache look for an index.php file first.