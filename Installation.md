There are two ways to install this application on your server. The first is simpler but requires a server with Imagick already installed and configured. The second is more complicated but starts from scratch.


## 2. Starting from scratch

This section assumes you know how to run commands on the web server.

#### 1. Install a fresh Ubuntu LAMP server

#### 2. Update  
Make sure everything is updated with:  
`sudo apt-get update && sudo apt-get upgrade`  

#### 3. Installing required software
Run the following commands:  
`sudo apt-get install imagemagick php5-imagick nodejs npm git`

#### 4. Clone app on server (home directory)
Navigate to the home directory and clone the code from Github right to the server
```
git clone https://github.com/axismaps/denison.git .
```

#### 5. Install and run bower  
Install the packages required for bower: 

`sudo npm install -g bower`

`ln -s /usr/bin/nodejs /usr/bin/node` - this creates a symbolic link between the word nodejs and node. Node is another package that is used for radio. NodeJS is the one we want, but Bower only understands "node" commands.  

`bower -version` - check to see if bower is installed and running correctly. You should get a version number.  

`bower install` - _Note:_ if you get an error complaining about sudo, run this command instead: `bower install --allow-root`  

#### 6. Install and run Gulp
Install Gulp:

`sudo npm install -g gulp`

Then run it while in the cloned directory:

`gulp`

#### 7. Move the files to the webserver directory
```
cd /var/www/html/
rm *
cp -r /usr/?? /var/www/html/
```

#### 8. Set proper permissions
Several files needs permissions set before they can run properly. Set the owner of the `php` and `csv` directories to the webserver:
```
cd /var/www/html/
sudo chown -R www-data:www-data php
sudo chown -R www-data:www-data csv
```

#### 9. Restart the server
`service apache2 restart` - Restart the server.

#### 10. Test page
Go the web server address using your browser and test that everything is working. You can delete `php/cache/xx.jpg` (where xx is any number - 37 is the first picture in the timeline so that's a good one to check) to test that Imagick is running properly. If the picture eventually shows even though you deleted it, it is working properly. If you get a `500 Internal Server error` in the console, then there is something wrong with the permissions. 