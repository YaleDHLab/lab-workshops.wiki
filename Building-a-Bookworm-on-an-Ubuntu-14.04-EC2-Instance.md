This guide assume you have a .pem file that corresponds to an Ubuntu 14.04 m4.large instance. 

If you don't have one of those, please follow [this guide](https://github.com/YaleDHLab/lab-workshops/wiki/Creating-an-EC2-Instance-on-AWS) to create the required pem file, then continue below.

# Installing Bookworm

```
# access the instance
ssh -i {{my-pem-file.pem}} ubuntu@{{my-public-dns}}

# enter a screen
screen

# install dependencies
wget https://raw.githubusercontent.com/YaleDHLab/lab-workshops/ubuntu-bookworm/bookworm/utils/prepare_ubuntu_bookworm.sh
sudo bash prepare_ubuntu_bookworm.sh

# you can use the following responses to the prompt questions
New password for the MySQL "root" user -> {{ passwordA }}
Repeat password for the MySQL "root" user -> {{ passwordA }}
Enter current password for root (enter for none) -> {{ passwordA }}
Change the root password? -> n
Remove anonymous users? -> y
Disallow root login remotely? -> y
Remove test database and access to it? -> y
Reload privilege tables now? -> y
Type a name for a MySQL User with all writing priveleges -> dbadmin
Type a password for [dbadmin], then hit [Enter] -> {{ passwordB }}
Retype the password for [dbadmin], then hit [Enter] -> {{ passwordB }}
Type a name for a MySQL User with read only priveleges, then hit [Enter] -> dbuser
Type a password for [dbuser], then hit [Enter] -> {{ passwordC }}
Retype the password for [dbuser] then hit [Enter] -> {{ passwordC }}
Log into MySQL with your origin root password -> {{ passwordA }}

# obtain bookworm source code
git clone https://github.com/Bookworm-project/BookwormDB
cd BookwormDB
git reset --hard 50113e9afe49595cb9d99f406e2d31f98e310da0

# install bookworm
sudo python setup.py install

# create a bookworm
cd ~
git clone https://github.com/bmschmidt/federalist-bookworm.git
mv federalist-bookworm federalist
make -C federalist

# relocate the cgi-bin script
sudo cp ~/BookwormDB/bookwormDB/bin/dbbindings.py /usr/lib/cgi-bin/

# build the gui
cd federalist
sudo chown ubuntu /var/www
bookworm build linechartGUI

# enable cgi-bin
sudo a2enmod cgi
sudo service apache2 restart

# move the installed web app to the proper location
sudo mv /var/www/federalist /var/www/html/

# identify your instance's public ip address
wget http://ipinfo.io/ip -qO -

# navigate to {{ your instance's public ip address/federalist }}
# e.g. http://52.43.181.52/federalist/
```

To see some meaningful trends in this data, click on the gear in the upper right,
select date_day from the Time dropdown, increase the smoothing if desired, and query
for 'federal'. You may need to query twice to get the visualization to load the
first time.

# Building a Bookworm with custom data

The steps above guide one through the process of creating a Bookworm using the Federalist data, but if you have a different data set for which you'd like to build a Bookworm, you can proceed as follows. First, issue the terminal commands above, which will provision your instance with the requisite materials for a custom Bookworm. 

#### 1) Preparing your data

You will then need to reformat your data into three distinct data structures, an `input.txt` file, a `jsoncatalog.txt` file, and a `field_descriptions.json` file, all documented in the [official Bookworm documentation](https://github.com/Bookworm-project/BookwormDB#required-files). 

If you prepare those files on your local machine, you will then need to upload your three files to your AWS instance. To do so, you will want to open a Unix shell. On Windows, you can use [GitBash](https://git-scm.com/downloads) or [Cygwin](https://www.cygwin.com/); on Unix you can open a terminal by pressing COMMAND+SPACEBAR, then typing terminal. After changing directories to the folder that has your three files, you can load your files onto your AWS instance by running the following commands:

```
# combine the files into a zip archive
mkdir custom_bookworm
mv input.txt jsoncatalog.txt field_descriptions.json custom_bookworm
tar -zcf custom_bookworm.tar.gz custom_bookworm

# copy the zip archive to the AWS instance (note the final :)
scp -i {{my-pem-file.pem}} custom_bookworm.tar.gz ubuntu@{{my-public-dns}}:

# relocate your terminal to your AWS instance
ssh -i {{my-pem-file.pem}} ubuntu@{{my-public-dns}}

# enter a screen
screen

# unzip your data
tar -zxf custom_bookworm.tar.gz
```

#### 2) Loading your data into a Bookworm

At this point, you should have a terminal in the root directory of your AWS instance. To verify that you have the right files in the right places, you can run the following commands:

```
sudo apt-get install tree
tree -L 2
```

The output of the second command should look like the following:

```
.
├── BookwormDB
│   ├── bookwormDB
│   ├── bookwormDB.egg-info
│   ├── build
│   ├── dist
│   ├── LICENSE.md
│   ├── Makefile
│   ├── README.md
│   ├── README.rst
│   ├── setup.cfg
│   ├── setup.py
│   └── tests
├── custom_bookworm
│   ├── field_descriptions.json
│   ├── input.txt
│   └── jsoncatalog.txt
├── custom_bookworm.tar.gz
├── federalist
│   ├── bookworm.cnf
│   ├── federalist.papers.xml
│   ├── field_descriptions.json
│   ├── input.txt
│   ├── jsoncatalog.txt
│   ├── Makefile
│   ├── otherStuff
│   ├── parseXML.py
│   ├── README.md
│   └── webpages
└── prepare_ubuntu_bookworm.sh
```
You may have additional files if you have been doing custom work on your instance, but if you don't see one of those files, please try repeating the steps above.

Once you have your data in this format, you can install a custom Bookworm by running the following steps:

```
# update your MySQL settings
cd ~
wget https://raw.githubusercontent.com/YaleDHLab/lab-workshops/ubuntu-bookworm/bookworm/utils/update_mysql_settings.sh
sudo bash update_mysql_settings.sh
sudo /usr/sbin/mysqld restart
sudo service mysql restart
sudo service apache2 restart

# install the custom Bookworm
cd custom_bookworm
bookworm init
bookworm build all
bookworm build linechartGUI

# relocate the app to the appropriate location
sudo mv /var/www/custom_bookworm /var/www/html/custom_bookworm

# identify your instance's public ip address
wget http://ipinfo.io/ip -qO -

# navigate to {{ your instance's public ip address/federalist }}
# e.g. http://52.43.181.52/custom_bookworm/
```

You should now see your custom data visualized!

# Troubleshooting

#### Visualization doesn't load

If the visualization doesn't load, you might try:
Open devtools in Chrome with COMMAND+OPTION+i, then refresh the page. 
Navigate to the Network tab of the dev tools, and check the requests that 
begin with dbbindings.py?query=...

If you click on those requests and get a json file that indicates there was a database error,
then the user requesting the data for the client does not have permission to query the database.
You may want to figure out which user is making those requests and then add them to the db.

To figure out the user that's making database requests, take a look at the logs (`sudo vim /var/log/apache2/error.log`) Then, to grant that user read permissions to the database, you
can do:

```
mysql -u root -p
{{ enter your root password when prompted }}
GRANT SELECT ON *.* TO '{{ the user that needs access }}'@'localhost';
FLUSH PRIVILEGES;
quit;
```
You can then try restarting apache2 (`sudo service apache2 restart`) and reloading the page.

#### Table 'tmp' is full

If your bookworm doesn't compile and you see an error that says `_mysql_exceptions.OperationalError: (1114, "The table 'tmp' is full")` as discussed [here](https://github.com/Bookworm-project/BookwormDB/issues/83), you might also try the following to update your mysql settings:

```
# run script to update mysql settings as discussed in the issue above
cd ~
wget https://raw.githubusercontent.com/YaleDHLab/lab-workshops/ubuntu-bookworm/bookworm/utils/update_mysql_settings.sh
sudo bash update_mysql_settings.sh
sudo /usr/sbin/mysqld restart
```

If these suggestions don't help or troubles persist, please feel free to [open an issue](https://github.com/YaleDHLab/lab-workshops/issues)!