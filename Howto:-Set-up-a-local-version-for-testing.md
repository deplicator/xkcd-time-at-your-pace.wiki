This is how to get a local version of this website up and running for development and testing.

Windows
-------
1. Download and install [XAMPP](http://www.apachefriends.org/en/xampp-windows.html) and open the XAMPP control center
2. Start Apache and MySQL
   * You Skype might use Apache's port; you can disable this in its Preferences / Advanced / Connection / Uncheck "Use ports 80 and 443 as altermative for incoming connections".
3. Open [localhost/phpmyadmin](http://localhost/phpmyadmin)
4. Go into the "Databases" tab and create a new database called "xkcd1190ayop"
5. Go into the "xkcd1190ayop" database (sidebar)
6. Go into the "Import" tab and from your repository import the file .../xkcdTime_atyourownpace/data/xkcd1190ayop_2013-05-25.sql (file name might change)
7. Go back to the XAMPP control panel and stop Apache and MySql
8. In the Apache row click the "Config" button and then the first entry (should be "Apache (httpd.conf)")
9. Change the following to your repository (".../xkcdTime_atyourownpace"):
  * DocumentRoot (by default on line 191)
  * &lt;Directory ... &gt; (by default on line 221)
10. Finally, in your repository, copy config-example.php to config.php and edit it, changing
  * the write and read user to "root" and
  * the write and read user password to ""
  * and if you want, you can also insert your bit.ly API credentials frome [here](https://bitly.com/a/your_api_key)
11. While your website is now completely functional, the actual frames are still missing; see [[HowTo: Get the images]] to fix this.

Linux
-----

This assumes that you already have cloned your fork locally and your terminal is in the local repository (i. e., the current directory is `.../xkcdTime_atyourownpace`).

1. Install software:  
   `sudo apt-get install apache2 mysql-server libapache2-mod-php5 php5-mysql` installs Apache and MySQL (if you're not on a Debian-based / apt-using distribution, you'll have to use a different command here)
2. Start your server:  
   `sudo mv /var/www /var/www_old &> /dev/null` moves whatever you previously had on localhost to `/var/www_old`  
   `sudo ln -s ~/git/xkcdTime_atyourownpace /var/www` creates `/var/www` as a symbolic link to your repository (if your repository is elsewhere, you'll have to adapt the first argument. `.` doesn't work!)
3. Set up the MySQL database:  
   `mysql -u root -p -h localhost` will ask you for a password; this is the one you set above. After this, the MySQL prompt will appear.  
   `create database xkcd1190ayop;` creates the database; don't forget the semicolon!  
   `exit;` exits from the MySQL prompt  
   `mysql -u root -p -h localhost xkcd1190ayop < data/xkcd1190ayop_2013-07-28.sql` imports the database (your file name may differ, just type `data/x[tab]`)
4. Set up your configuration:  
   `cp config-example.php config.php`  
   Edit your config.php (for example: `gedit config.php` or `nano config.php` or `emacs config.php` or `vim config.php`) and replace the following:
   * "your write user" and "your read user" is "root"
   * "your write user password" and "your read user password" is the password that you set in the first call (installing software)
   * Not required: "bitly Username" and "bitly API Key" are your bitly API credentials which you can get [here](https://bitly.com/a/your_api_key).
5. (optional) Depending on your system, you might have to manually give your apache server (usually user `www-data`) read/write permissions to your git system. For example, on a fresh Linux Mint, the following works:
```bash
sudo adduser www-data www-data # add user www-data (apache) to group www-data (by default, this group exists but is empty)
sudo adduser $USER www-data # add yourself to this group, so you can still edit everything
sudo chown :www-data -R . # change the owning group of the entire repository to www-data
sudo chmod g+rw -R . # allow the owning group to read and write to the entire repository
```
6. While your website is now completely functional, the actual frames are still missing; see [[HowTo: Get the images]] to fix this.
