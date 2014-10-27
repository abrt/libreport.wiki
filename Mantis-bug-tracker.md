# Features of MantisBT reporter
* find duplicate bug issue
* create new bug issue
* upload and attach file to the already created issue
* add new comment to the existing bug issue

# Installing MantisBT on Linux
## Server Software Requirements installing
Mantis Bug Tracker requires webserver, PHP and Database. In this case were used Apache webserver, MySQL database and operating system Fedora 21.

Apache can be installed as follows
.. code:: bash
    sudo yum install httpd

to start Apache type follows
.. code:: bash
    sudo systemctl start httpd

MySQL can be installed as follows
.. code:: bash
    sudo yum install mysql mysql-server

and start it by command
.. code:: bash
    sudo systemctl start mysqld

PHP can be installed as follows
.. code:: bash
    sudo yum install php php-mysql

## Installing MantisBT
1. Download MantisBt from the official web site http://www.mantisbt.org/download.php
2. Copy the downloaded file to the /var/www/html/
3. Extract the file as follows
 .. code:: bash
    tar -xzf mantisbt-1.2.x.tar.gz
4. You can rename the folder to something simlier. For example
.. code:: bash
    mv mantisbt-1.2.x mantisbt
5. From your web browser execute the installation scrips as follows (where localhost is your server address)
    http://localhost/mantisbt/admin/install.php
6. Follow the instructions of the install script (For more details see MantisBT manual http://www.mantisbt.org/manual/admin.install.new.html)
7. Once it is installed, you can log to the mantisBT as administrator (Username: administrator Password: root)