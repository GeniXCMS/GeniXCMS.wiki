Before we can run your website, we have to install it first. Below are the step to install it.
* Prepare your MySQL Database
* Importing SQL
* Editing file config.php
* Upload all files
* Settings up Friendly URL
* Login to Backend and continue to Configuration.

## Preparing Your MySQL Database
Before we started, we have to prepare the MySQL Database. Every each Hosting provider had their own settings for adding the MySQL database. 

### CPanel
For Cpanel User. Below are how to create database. Creating a MySQL database with cPanel, which is included in all of SiteGround's hosting plans, can be easily accomplished. In order to create a MySQL database on your hosting account, you need to log in cPanel. This can be done by either using the Go to cPanel button in the Customer Area ->My Accounts section or by entering one of the following URLs in your web browser:

http://yourdomainname.com/cpanel

Login with Your CPanel username and password provided by your hosting provider.

* On your CPanel, go to the database section. Click on the MySQL Database.
* In order to create a new database you need to enter the desired name for the database in the New Database field and click on the Create Database button.
* A confirmation screen will be displayed, informing that the database has been successfully created.
* After that, create your database username. Click Submit to save your MySQL username.
* You will be redirected to a screen where you will be prompted to choose the desired privileges. It is advisable to select All Privileges and click on the Make Changes button.
* And now you have Database **Username** and **Password** ready.

## Importing SQL
After the database was created and the user was assigned to the database, now continue with importing the SQL.
* Go to the PHPMyAdmin, Click it on the panel with PHPMyAdmin icon.
* After the PHPMyAdmin window is opened, browse to your database. After that click import menu.
* Browse the SQL File. Pick the file.
* And  after that clock GO button on the bottom of the page.

## Editing file config.php
After preparing the database is ready, it's now continue with settings up the script. First we take a look at the config.php file. 

Go to this directory : genixcms -> inc -> config
Open config.php with text editor you have, eg: notepad, notepad++, sublime, bluefish, etc.

`<?php`

`define('GX_URL' , 'http://localhost/genixcms');` // replace this with your own domain, this is must. Currently this variable is still used as main variable. Will be removed on the next update.
 
`// DB CONFIG`

`define('DB_HOST', 'localhost');` // set your database hostname, default is localhost

`define('DB_NAME', 'user_newdatabase');` // set your databasename

`define('DB_PASS', '');` // set your database password

`define('DB_USER', 'user_newuser');` // set your database username

`define('DB_DRIVER', 'mysql');` // leave it as mysql, no more dbdriver tested yet.

 
 
`define('THEME', 'default');` // you can replace it with your themes.

`define('GX_LANG', 'english');` // currently we are still managing the language.

`define('SMART_URL', false);` //set 'true' if you want use SMART URL (SEO Friendly URL)

`define('GX_URL_PREFIX', '.html');` // if you set this, you must replace the .htaccess file.

`define('SECURITY', '9234qrioq@)(1-k23#-01iqjiq012iajdq');` // don't remove, or replace this part. this is for security and password generator.


fill in the necessary value. After the values are set, save it. 

## Upload all Files
After setting up is done, now it's time to upload it to your webhosting. If you don't know your Hosting Login and Password, please ask your hosting provider. 

There are so many ways, one easiest is using FTP.

Open FTP program, eg: filezilla, cuteFTP, etc.

Fill in the server host or IP, server username, and password. After all is filled, just connect it. 


## Settings Up Friendly URL
If you are using friendly URL, as you setting at the config.php file. Next step is activating the .htaccess files. On your ftp, right click htaccess.txt and rename it to .htaccess

## Login to BackEnd
After finish, go to http://yourdomain.com/gxadmin/

Login with this username and password :

username : **admin**
password : **admin**

You can change the password later.