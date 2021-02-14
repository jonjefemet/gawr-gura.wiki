Open port 3306 in the server firewall 

`sudo ufw allow mysql/tcp`

Edit the MySQL configuration file and find the line containing:

`bind-address=127.0.0.1`

Comment out this line by placing a hash (#) symbol at the beginning, so that it looks like this:

`#bind-address=127.0.0.1`

Save the file.

At the server console, allow remote access to the database server using the MySQL command line client. Use the following command, remembering to replace PASSWORD with the application password from the first step:

`grant all privileges on *.* to 'root'@'%' identified by 'PASSWORD' with grant option`

When prompted for a password, enter the default password bitnami. In case you have changed the default password, enter the new password.

Restart the server

`sudo /opt/bitnami/ctlscript.sh restart mysql`