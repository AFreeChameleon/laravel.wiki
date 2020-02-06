# Set up laravel environment on Windows

`cd C:/xampp/htdocs`

`composer global require laravel/installer`

`laravel new <name>`


***

Go into file explorer and find C:/xampp/apache/conf/extra

And you need to find the httpd-vhosts.conf and add another virtual host. All we need is the server name and document root.

DocumentRoot is where the public folder in the new laravel app is e.g 


`DocumentRoot "C:/xampp/htdocs/lsapp/public"`

`ServerName lsapp.test`


### Note

Cannot have an extension of .dev for browsers

***

We also need another virtual host at the top with

`<VirtualHost *:80>`

`  DocumentRoot "C:/xampp/htdocs"`

`  ServerName localhost`

`</VirtualHost>`

***

We need to edit one more file in:

`C:/Windows/System32/drivers/etc`

and open hosts.

At the bottom, add: 

`127.0.0.1  localhost`

`127.0.0.1  lsapp.test`

***

And now restart apache