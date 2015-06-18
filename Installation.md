There are two ways to install this application on your server. The first is simpler but requires a server with Imagick already installed and configured. The second is more complicated but starts from scratch.

## 1. Pre-built Binary

#### 1. Download
Download the latest release as a prebuilt binary from [here](https://github.com/axismaps/denison/releases). Choose `public.zip`.

#### 2. Extract and Upload
Extract the zip file and upload to the web-server using an FTP program. The destination should be `/var/www/html`.

#### 3. Change permissions
Both the `php` and `csv` folder need different permissions in order to run properly. Change the owner/group to `www-data:www-data` for each of those folders. This needs to be done from the command line on the server - see [step 8](https://github.com/axismaps/denison/wiki/Installation#8-set-proper-permissions) below.


## 2. Starting from scratch

This section assumes you know how to run commands on the web server.

#### 1. Install Ubuntu (the latest LTS version) on a server  
Install [Ubuntu](http://www.ubuntu.com/download/server) on the server.

Install the apache web-server:

`sudo apt-get install apache2`

You can check that the web-server was successfully installed by going to the IP address of your web-server. You should see the **Apache2 Ubuntu Default Page**.

#### 2. Update  
Make sure everything is updated with:  
`sudo apt-get update && sudo apt-get upgrade`  

#### 3. Installing required software
Run the following commands:  
`sudo apt-get install imagemagick php5-imagick nodejs npm git`

#### 4. Clone app on server (home directory)
Navigate to the home directory and clone the code from Github right to the server. *Note the trailing period*
```
cd /home/
git clone https://github.com/axismaps/denison.git
cd denison
```

#### 5. Install and run bower  
Install the packages required for bower: 

`sudo npm install -g bower`

`ln -s /usr/bin/nodejs /usr/bin/node` - this creates a symbolic link between the word nodejs and node. Node is another package that is used for radio. NodeJS is the one we want, but Bower only understands "node" commands.  

`bower -version` - check to see if bower is installed and running correctly. You should get a version number.  

`bower install` - _Note:_ if you get an error complaining about sudo, run this command instead: `bower install --allow-root`  

#### 6. Install and run Gulp
Install Gulp:

`npm install -g gulp`

Install all the dependencies:

`npm install`

Then run it while in the cloned directory:

`gulp`

#### 7. Move the files to the webserver directory
```
cd /var/www/html/
rm *
cp -r ~/denison/public/. /var/www/html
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