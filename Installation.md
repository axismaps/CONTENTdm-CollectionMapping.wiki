This guide assumes you are starting from a fresh LAMP install and can both FTP to the file directory and can run commands on the web server.  

#### 1. Update  
Make sure everything is updated with:  
`sudo apt-get update && sudo apt-get upgrade`  

#### 2. Installing Imagick  
Run the following commands:  
`sudo apt-get install imagemagick`  
`sudo apt-get install php5-imagick`  

Then restart the server with:  
`service apache2 restart`  

#### 3. Upload app to server  
Upload the application files (except for `.git` folder, `.gitignore` and `.gitmodules` files, and the `bower_components` folder) to `/var/www/html/` using an FTP program.  

#### 4. Install and run bower  
Install the packages required for bower:  
`sudo apt-get install nodejs`  
`sudo apt-get install npm`  
`sudo apt-get install git`    
`sudo npm install -g bower`  
`ln -s /usr/bin/nodejs /usr/bin/node` - this creates a symbolic link between the word nodejs and node. Node is another package that is used for radio. NodeJS is the one we want, but Bower only understands "node" commands.  

`bower -version` - check to see if bower is installed and running correctly. You should get a version number.  

Navigate to the app folder:  
`cd /var/www/html`  
`bower install` - _Note:_ if you get an error complaining about sudo, run this command instead: `bower install --allow-root`  

#### 5. Set proper permissions
Several files needs permissions set before they can run properly.  
`cd /var/www/html` - navigate to the main folder of the application  
`sudo chown -R www-data:www-data php` - sets the owner/group of the php folder to the webserver  
`sudo chmod -R 755 php/cache` - set the cache folder permissions correctly for the app  

#### 6. Restart the server
`service apache2 restart` - Restart the server.

#### 7. Test page
Go the web server address using your browser and test that everything is working. You can delete `php/cache/xx.jpg` (where xx is any number - 37 is the first picture in the timeline so that's a good one to check) to test that Imagick is running properly. If the picture eventually shows even though you deleted it, it is working properly. If you get a `500 Internal Server error` in the console, then there is something wrong with the permissions. 
