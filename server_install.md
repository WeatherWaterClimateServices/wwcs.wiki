Here are the steps to install the server side components on a fresh [Ubuntu22.04 server](https://ubuntu.com/download/server) install (it is recommended to stick to [Long Term Support](https://ubuntu.com/about/release-cycle) releases as you probably don't want to migrate your system twice a year like with non-LTS releases).

When performing the distribution installation, there is no need to install any server component as what is required will be installed later.

[[_TOC_]]

# Basic packages and configuration
## basic packages
<details>
<summary>Some packages that are optional but can make your life easier</summary>

The following packages are not strictly necessary but provide a better user experience when working on the system.
```
apt install joe
```
</details>

## Optional: console configuration
<details>
<summary>If you want to enjoy a larger and more readable [console](https://en.wikipedia.org/wiki/Virtual_console), follow these steps!</summary>

 * as sudo, edit file `/etc/default/grub` and add the following configuration key `GRUB_GFXPAYLOAD_LINUX=1600x1200` (here in order to get a 1600x1200 screen size)
 * update grub with `sudo update-grub` and reboot
 * you can also change the console fonts with either:
    * `sudo dpkg-reconfigure console-setup` (then make sure the *UTF-8* encoding is selected, then keep the default *Guess optimal character set* and then select the font family and font size that you want)
	* or directly edit file `/etc/default/console-setup`, for example such as
```
ACTIVE_CONSOLES="/dev/tty[1-6]"
CHARMAP="UTF-8"
CODESET="guess"
FONTFACE="TerminusBold"
FONTSIZE="16x32"
```
</details>

## Optional: virtualized systems
<details>
<summary>This only applies to virtualized systems, such as when running within [VirtualBox](https://www.virtualbox.org/)</summary>
If running on VirtualBox (for example for testing), you have to configure port forwarding in order to be able to ssh to your virtual system. Depending on if your are using VirtualBox's GUI or from the command line, this is done differently. When running on Ubuntu you have to make sure that the native kernel for virtual machines is not running. Otherwise it has to be switched off with `sudo rmmod kvm_intel kvm`. To make sure that this change is permanent add "blacklist kvm-intel" to the following line to the file  ` `/etc/modprobe.d/blacklist.conf`.

### From the Graphical User Interface:
 1. Make sure the virtual system is not running (so shut it down if necessary with `sudo shutdown now`)
 2. Port forwarding for ssh
    * select the system, click on *configuration* > *Network*. Then select the proper adapter (most probably *Adapter 1*). Edit the advanced setting *Advanced* > *Port Forwarding* and add a new forwarding rule such as "*ssh | TCP | 127.0.0.1 | 2222 | 10.0.2.15 | 22*" in order to forward all connections on localhost port 2222 to port 22 of the virtual host 10.0.2.15 (this IP is the virtual host ip that you can find by running `ip a` in its console)
    * now you can ssh to the virtual host with `ssh {username}@localhost -p 2222
 3. Port forwarding for the web server
    * select the system, click on *configuration* > *Network*. Then select the proper adapter (most probably *Adapter 1*). Edit the advanced setting *Advanced* > *Port Forwarding* and add a new forwarding rule such as "*http | TCP | 127.0.0.1 | 8080 | 10.0.2.15 | 80*" in order to forward all connections on localhost port 8080 to port 80 of the virtual host 10.0.2.15 (this IP is the virtual host ip that you can find by running `ip a` in its console)
    * add another similar entry for https: "*https | TCP | 127.0.0.1 | 4430 | 10.0.2.15 | 443*"
    * now you can connect to the web server (when it runs!) by giving the *http://localhost:8080* url in your browser navigation bar (as well as *https://localhost:4430* for the https version)

### From the Command Line Interface:
 1. Preparation
    * Get the virtual image VM name (if you don't remember it, you can get it with `vboxmanage list vms`)
    * Make sure the virtual system is not running, shut it down from outside the virtual system with `VBoxManage controlvm "{VM_name}" acpipowerbutton` (avoid `poweroff` because data may be lost)
 2. Port forwarding configuration
    * Port forwarding for ssh: `VBoxManage modifyvm "{VM_name}" --natpf1 "ssh,tcp,,2222,,22"`
    * Port forwarding for the web server `VBoxManage modifyvm "{VM_name}" --natpf1 "http,tcp,,8080,,80"` and `VBoxManage modifyvm "{VM_name}" --natpf1 "https,tcp,,4430,,443"`
    * You can also delete existing rules with `VBoxManage modifyvm "{VM_name}" --natpf1 delete "{forwarding_rule_name}"`
 3. Restarting and testing
    * Now restart the VM: `VBoxManage startvm "{VM_name}" --type headless`
    * now you can connect to the web server (when it runs!) by giving the *http://localhost:8080* url in your browser navigation bar (as well as *https://localhost:4430* for the https version)
 4. Please note that you can also save a VM current state with `vboxmanage export "{VM_name}" -o {VM_name}.ova`, import a saved backup with `vboxmanage import {VM_name}.ova` and much more command line options described in the [official documentation](https://www.oracle.com/technical-resources/articles/it-infrastructure/admin-manage-vbox-cli.html)
 5. Increase network adapter speed: `VBoxManage bandwidthctl "{VM_name}" add "NetworkGroup" --type network --limit 1000` and `VBoxManage modifyvm "{VM_name}" --nicbandwidthgroup1 "NetworkGroup"`

### Port forwarding on the host system
Linux does not allow non-privileged users run processes on ports < 1024. This means that you can not forward port 80 (for http) of the guest VM to port 80 of the host. One way to walk around this problem is to redirect traffic (here with [iptables](https://www.frozentux.net/documents/iptables-tutorial/) firewall rules) from the host port 80 to the host port 8080 that itself is forwarded to port 80 of the guest. The same also applies to port 443 (for https).
```mermaid
flowchart LR
    A(Client - http) --> B[Host:80]
    B --> |iptables| C[Host:8080]
    C -->|VirutalBox <br/> port forwarding| D[Guest:80]
```
```mermaid
flowchart LR
    A(Client - http) --> B[Host:443]
    B --> |iptables| C[Host:4430]
    C -->|VirutalBox <br/> port forwarding| D[Guest:443]
```
 1. Redirect http traffic (as *root* or *sudo*)
    * Redirect all incoming traffic on all public interfaces from port 80 to port 8080 `iptables -A PREROUTING -t nat -p tcp --dport 80 -j REDIRECT --to-port 8080`
    * Redirect all localhost traffic from port 80 to port 8080 `iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 80 -j REDIRECT --to-ports 8080`
    * Optional rule: redirect all localhost traffic directed to the public IP (or hostname) of the service `iptables -t nat -I OUTPUT -p tcp -d {hostname.ch} --dport 80 -j REDIRECT --to-ports 8080`
 2. Redirect https traffic (as *root* or *sudo*)
    * Redirect all incoming traffic on all public interfaces from port 443 to port 4430 `iptables -A PREROUTING -t nat -p tcp --dport 443 -j REDIRECT --to-port 4430`
    * Redirect all localhost traffic from port 443 to port 4430 `iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-ports 4430`
    * Optional rule: redirect all localhost traffic directed to the public IP (or hostname) of the service `iptables -t nat -I OUTPUT -p tcp -d {hostname.ch} --dport 443 -j REDIRECT --to-ports 4430`
 3. Make these rules persitent
    * Install *iptables-persistent* with `sudo apt install iptables-persistent`
    * Update persistent iptables with new rules: `sudo iptables-save > /etc/iptables/rules.v4` (for IPv4) or `sudo ip6tables-save > /etc/iptables/rules.v6` (for IPv6)

### Autostart at boot

To automatically start the virtual machine when the server boots, add the
`/etc/systemd/system/vbox_wwcs.service` service file. The contents of this file are
available as well in the repo, in `ServerSetup/systemd/vbox_wwcs.service`.

Then, to start/stop the virtual machine with systemd:

    systemctl start vbox_wwcs
    systemctl stop vbox_wwcs

To enable the service so it runs at boot:

    systemctl enable vbox_wwcs

</details>

## Securing ssh access
By default, ssh authenticates users by logins and passwords. This leaves it open to [dictionary attacks](https://en.wikipedia.org/wiki/Dictionary_attack) (although if the logins/passwords are reasonably safe, it should still offer a good security). In order to get very high security, it is recommended to disable passwords authentication and only rely on [public/private keys](https://en.wikipedia.org/wiki/Public-key_cryptography).

 1. Setup the public keys of the users who should have ssh access
    * get the public keys of the users who need to be able to login (a default set of users is provided in the *pubkeys* folder of the repository, see [Cloning the project repository](#cloning-the-project-repository))
    * in the user's home directory, create a *.ssh* directory belonging to that user with permissions 700 `mkdir .ssh; chmod 700 .ssh`
    * in this directory, create a file named *authorized_keys* with permissions 600 `cd .ssh; touch authorized_keys; chmod 600 authorized_keys`
    * append all public keys of users who should be able to login with this username `cat {public key file} >> authorized_keys`
    * make sure the *.ssh* directory and all its content belong to the target username! If not, do `cd {user home}; chown {username}:{groupname} .ssh -R`
 2. Configure the ssh daemon to only accept key-based authentication
    * edit (as sudo) the file */etc/ssh/sshd_config* and uncomment the line *#PasswordAuthentication yes* and set it to *no* so it becomes `PasswordAuthentication no`. If there is another entry at the end of the file that reads *PasswordAuthentication yes*, delete it.
    * restart the ssh dameon `sudo systemctl restart sshd`

# Database, web server and php

## Cloning the project repository
In order to manage all files necessary for the project (including example system configuration files), we rely on our [gitlab forge](https://code.wsl.ch/bavay/wwcs). So first, you have to clone the repository somewhere and then copy the files at the right location for the operational deployment.

 * install git if needed (it should already be there) `sudo apt install git`
 * got to your home, make a directory to host the source codes `cd ~; mkdir src; cd src`
 * clone the repository with `git clone https://gitlabext.wsl.ch/bavay/wwcs.git`

## Nginx configuration
Nginx must first be installed and then configured:
 1. Install nginx `sudo apt install nginx`
 2. Configure the general nginx settings in */etc/nginx/nginx.conf*
    * in the *http* section, add the following keys after *tcp_nopush on;*
        * `tcp_nodelay on;`
        * `keepalive_timeout 65;`
 3. Configure the wwcs site
    * copy the site configuration file from the repository `cp /home/{user who cloned the repository}/src/wwcs/ServerSetup/nginx/wwcs.conf /etc/nginx/conf.d`
    * edit the line with *server_name* to contain your server name
    * delete the default site that has been automatically created when installing nginx: `rm /etc/nginx/sites-enabled/default`
    * test the configuration file with `nginx -t`
    * restart nginx to take it into account `sudo systemctl restart nginx`
    * if you later want to disable this site configuration file, simply change its extension such as `sudo mv wwcs.conf wwcs.dis`
    * Please note that on Debian derivatives, there are two additional sub-directories: *sites-available* and *sites-enabled*. This is Debian's try to make Nginx's configuration more similar to Apache's. As this is not Nginx's native way of doing things and therefore could even get dropped in future releases, this is not the way we configure Nginx here.
 4. Install php
    * by default, Ubuntu installs the Apache web server together with php. In order to avoid it, you have to request a specific version of php as well as php-fpm. The current, up-to-date php version provided with Ubuntu22 is version 8.1
    * install the following packages: `sudo apt install php8.1 php8.1-common php8.1-cli php8.1-fpm php-common php8.1-opcache php8.1-readline php8.1-mbstring`
    * you can check that php-fpm is running properly: `sudo systemctl status php*-fpm.service`
 5. Configure php-fpm (it is responsible for connecting nginx with php)
    * copy the pool configuration file from the repository `cp /home/{user who cloned the repository}/src/wwcs/ServerSetup/php-fpm/wwcs.conf /etc/php/8.1/fpm/pool.d/wwcs.conf` (here assuming that you are using php-8.1)
    * copy the *fastcgi.conf* configuration file from the repository `cp /home/{user who cloned the repository}/src/wwcs/ServerSetup/nginx/fastcgi.conf /etc/nginx/`
    * create the necessary groups and users: `sudo groupadd php_fpm_group` and `useradd -g php_fpm_group php_fpm_user` (the *www-data* group and user should already have been created when installing nginx)
    * test the configuration file with `nginx -t`
    * restart nginx and php-fpm: `sudo systemctl restart nginx; sudo systemctl restart php*-fpm`
 6. Test the installation
    * create a small php file with `sudo echo "<?php echo phpinfo();?>" > /var/www/html/info.php` and make sure that the group *www-data* can read it
    * in a browser, go to your server url and request *info.php* (for example, *http://localhost:8080/info.php* for a virtualized system) and you should get a full page of php information
    * make sure you delete the *info.php* file after you're done!

<details>
<summary>Toubleshooting php installation</summary>
Unfortunately, php is not as well integrated into Nginx as it is into Apache (as by design Nginx tries to remain slimer). This can lead to some issues when configuring php to work with Nginx. Here are some of the steps to check what could be wrong:

 * add the line `fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;` on top of file */etc/nginx/fastcgi.conf* if not already present (see the example file in the repository under *ServerSetup/nginx/fastcgi.conf*)
 * check that the path given in */etc/nginx/conf.d/wwcs.conf* as *fastcgi_pass* is correct (ie check that the file exists)
 * check the permission of files in your server root (it should be */var/www/html*): the group *www-data* should have read access
 * you can always test the nginx configuration for syntax errors with `nginx -t`
 * make sure there is no other site listening on the same ports (for example, the default site that does not enable php)
 * if something does not work, check the nginx log files at */var/log/nginx/error.log* and the php-fpm log files at */var/log/php8.1-fpm.log*

</details>

<details>
<summary>Updating php to versions not provided by Ubuntu</summary>

Php is a critical piece of software (as it is directly exposed to the outside world) and therefore must be kept up to date, at least in terms of security updates. You can check the status of various php versions from the support point of view (both bug fixes and security updates) on [php.net](https://www.php.net/supported-versions.php). It is possible to install more recent versions of php than provided by Ubuntu by relying on a (here very well known) [ppa](https://launchpad.net/~ondrej/+archive/ubuntu/php):

 * add some additional software: `sudo apt install software-properties-common`
 * add the ppa: `sudo add-apt-repository ppa:ondrej/php`
</details>

## MySQL configuration
The database engine that we use is [MariaDB](https://mariadb.org/), a fork of MySQL. First, you have to install it together with the php packages that will enable php to interact with the database:
 1. Install MariaDB
    * install mariadb-server: `sudo apt install mariadb-server`
    * install the mysql plugin for php: `sudo apt install php-mysql`
    * secure the database: run `sudo mysql_secure_installation` and answer the questions (if you set a root password, do not forget to write it down somewhere!)
 2. Create the databasses and users
    * create the *wwcs* user: `mysql -u root -e "CREATE USER 'wwcs'@'localhost' IDENTIFIED BY '{your wwcs password}';"`
    * create the databases with `mysql -u root -p < 0000_init.sql` (from the ServerSetup/MySQL folder)
    * apply the database updates available in the same folder, in order: `mysql -u root -p < 0001_climavue50.sql` etc.
    * create the *observer* user: `mysql -u root -e "CREATE USER 'observer'@'localhost' IDENTIFIED BY 'CaCHTajSQL21.';"`
    * grant the necessary privileges to the *wwcs* user on the different databases: 
    * ```mysql -u root -e 'GRANT INSERT, UPDATE, DELETE, SELECT on Machines.* TO 'wwcs'@'localhost' WITH GRANT OPTION;' mysql -u root -e 'GRANT INSERT, UPDATE, DELETE, SELECT on SitesHumans.* TO 'wwcs'@'localhost' WITH GRANT OPTION;' mysql -u root -e 'GRANT INSERT, UPDATE, DELETE, SELECT on WWCServices.* TO 'wwcs'@'localhost' WITH GRANT OPTION;'```
    * grant the necessary privileges to the *observer* user on the *wwcs* database: `mysql -u root -e 'GRANT SELECT on wwcs.* TO 'observer'@'localhost' WITH GRANT OPTION;'`
    * you can check that everything went well by running `mysql wwcs -u wwcs -p -e 'show tables;'` (you will be prompted for the *wwcs* user database password)
 4. Create a view command for the Machines table so that it automatically concatenates the different loggers that have been operating on a specific site: 
    * Install the view v_machineobs ``` use Machines; CREATE OR REPLACE VIEW v_machineobs AS SELECT
    D.siteID, S.* FROM MachineObs S
    INNER JOIN MachineAtSite D ON D.loggerID = S.loggerID
        AND S.timestamp >= COALESCE(D.startDate, now())
        AND S.timestamp <= COALESCE(D.endDate, now());```

Please note that all database commands that are given here assume that it is possible to connect to the database without password from the local system (going through socket). If this is not the case, add the *-p* option that will then prompt you for your database password.

<details>
<summary>Migrating data from an existing WWCS database</summary>

This relies on the [Mysqldump](https://simplebackups.com/blog/the-complete-mysqldump-guide-with-examples/) utility that is normally installed with mysql / mariadb. This currently only works when the old and the new database have the same tables and fields! So, follow these steps:
 1. Dump the data from the existing database `mysqldump -u root --skip-lock-tables --single-transaction --no-create-info --insert-ignore wwcs | gzip > wwcs.sql.gz`
 2. Copy the data from the old to the new system `scp {user}@{old system}:/{path}/wwcs.sql.gz /home/{user who cloned the repository}/`
 3. Load the data into the new system `gunzip < /home/{user who cloned the repository}/wwcs.sql.gz | mysql -u root wwcs`. The data loading will take much more time than the dumping on the old system (it needs to perform lost of *insert* statements) (Omar: here the access to the database with the root is working, only through the wwcs user and password, I have to call instead `mysqldump -u wwcs -p --skip-lock-tables --single-transaction --no-create-info --insert-ignore wwcs | gzip > wwcs.sql.gz` and `gunzip < /home/{user who cloned the repository}/wwcs.sql.gz | sudo mysql -u root wwcs` )

When migrating a live system, it might make sense to perform the following steps in order to minimize down time:
 * Dump the data from the existing database as given in step (1)
 * Load the data into the new system as laid out in step (2) (this might take a long time)
 * Stop the web server on the old system `sudo systemctl stop nginx`
 * Dump only the data that is newer from a given ISO formatted date (here *2023-02-14*) from the existing database `mysqldump -u root --skip-lock-tables --single-transaction --where="received > '2023-02-14'" --no-create-info --insert-ignore wwcs | gzip > wwcs.sql.gz` (the '--insert-ignore' is here to prevent errors when reloading the same data)
 * Load this data into the new system as laid out in step (2)
 * put the new system online
 * (Omar: the database can only be migrated a second time when doing this step, since other tables e.g. metadata will have a conflict: duplicate of primary keys)

</details>

<details>
<summary>Database credentials for Apache</summary>

Apache is currently not used anymore by WWCS, these instructions are kept as an older system still relies on it. For Apache, the database credentials are not hard-coded but saved as environment variables in Apache's *envvars* file:
```
export WWCS_username="XXX"
export WWCS_passwd="XXX"
```
Then in the site's configuration, these variables are pushed to php (include the following within the *virtualhost* definition):
```
setEnv WWCS_username ${WWCS_username}
setEnv WWCS_passwd ${WWCS_passwd}
```
For cron jobs running php (such as for parsing the submitted data), you need to export the variables before calling php:
```
export WWCS_username="XXX"; export WWCS_passwd="XXX"; /usr/bin/php -f /var/www/html/parse_data.php
```
</details>

## Installing WWCS server code
All these file are provided on our [gitlab repository](https://code.wsl.ch/bavay/wwcs).

 1. Copy the necessary files where they belong to on the server:
    * go to the web server root `cd /var/www/html`
    * remove default files `sudo rm index.nginx-debian.html` (if there is still a *info.php* file, please remove it)
    * copy the web server files `sudo cp -R /home/{user who cloned the repository}/src/wwcs/web/* .`
 2. Set proper permissions on the web server files
    * set ownership to the *root* user and the *www-data* group `sudo chown -R root:www-data /var/www/html`
    * one files, set *rwx* permission for the owner and *r* permission for all others `sudo find /var/www/html/ -type f | xargs -i chmod 644 {}`
    * on subdirectories, set *rwx* permission for the owner and *rx* permission for all others `sudo find /var/www/html/ -type d | xargs -i chmod 755 {}`
 3. Set the [cron job](https://en.wikipedia.org/wiki/Cron)
    * the data received by the stations is parsed every 10 minutes with a cron job
    * start crontab in order to add a cron job `crontab -e` (the first time, it will ask you to choose which text editor you want to use)
    * replace the content that you see by the content of */var/www/html/crontab.txt* (more specifically, you want to have *MAILTO=""* at the begining of the file as well as the last line that defines your cron job).
    * make sure that you replace the password placeholder by the actual database password of the wwcs user! And do not forget to add a line break after the cron job definition, otherwise cron will complain
    * save your edit
    * you can control that your cron job has been successfully submitted with `crontab -l`

## SSL configuration
The SSL certificate and configuration are provided by [Let's encrypt](https://letsencrypt.org/). This is managed by the [certbot](https://certbot.eff.org/) client:
 * In case you are running in a virtualized system, you have to either forward ports 80 and 443 to 80 and 443 (respectively) between the host and the guest or rely on DNS TXT record validation (see [Certbot manual](https://eff-certbot.readthedocs.io/en/stable/using.html) in the *Getting Certificates > Manual* section)
 * Install certbot `sudo apt install certbot python3-certbot-nginx`
 * Run certbot `sudo certbot` and answer the questions (allow it to configure all web hosts that are found)

Debian configuration includes a systemd timer and a cron file that both renew the
certificates. This is redundant and adds clutter to the logs, so we comment out the
cron job:
 * Edit the `/etc/cron.d/certbot` file and comment out the job: `#0 */12 * * * [...]`
The state of the timer can be verified with `systemctl status certbot.timer`

## Deployment of Python APIs

A series of APIs are needed to manage the data transfer of the low-cost stations (replacement of .php routines) and to exchange the information of the WWC Services. The scripts are stored in the folder 'wwcs/ServerBackend/IntoTheDB'. 

A number of python libraries are required to operate the APIs. Make sure that 'python3' is already installed (previous step, WWCS deployment). 

Call the following installation of packages (should be included into a virtual environment in the future): ```sudo apt install gunicorn; 
sudo pip3 install -r requirements.txt```

After that, to deploy the APIs, follow the next steps: 

 * Copy the service files to the following path `sudo cp wwcs/ServerSetup/systemd/*service /etc/systemd/system`
 * Modify the files such that the 'WorkingDirectory', 'ExecStart' and 'User' align with paths where the repository has been cloned and with which user the system is running
 * Start the services individually e.g. `sudo systemctl start wwcsapi` and verify that it's has started properly `sudo systemctl status wwcsapi`. Otherwise check if all required libraries are installed.
 * Once the service is running call e.g. `sudo systemctl enable wwcsapi` to ensure that the service starts automatically if the server is rebooted. Repeat the procedure for all required APIs. 

# Installation of WWCS applications

This repository includes a set of routines to automatically retrieve and post-process observation data from the WWCS database and ECMWF forecasts. The data is then post-processed using a Ensemble Model Output Statistics (EMOS) approach using linear prediction of the observations using different model fields (see Rayjczak et al. 2022, to be submitted). The post-processing is also done at locations where there is no station using the global EMOS approach (gEMOS) including geospatial indicators such as topographic position index (TPI).

Using the post-processed forecast a number of service applications are available: 1) A forecasting dashboard that shows the post-processed forecasts and weather icons on these locations, 2) A platform for early warning of heat and cold waves, 3) A irrigation scheduler for crops and 4) A platform to inform planting and harvesting of potatoes and wheat. All applications can be accessed through the main page `wwcs.tj/home'.


## Installation base packages for R
We want to install the r-base packages and a few additional libraries and finally [R-Studio Server](https://posit.co/products/open-source/rstudio-server/):
 1. In order to get RStudio, you need to add another repository to the system:
    * Install two helper packages: `sudo apt install --no-install-recommends software-properties-common dirmngr`
    * Get the repository key that is used to sign the packages and add it to the system: `wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc | gpg --dearmor > /etc/apt/trusted.gpg.d/cran_ubuntu.gpg`
    * Add the repository to the list of known repositories `sudo sh -c 'echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/cran_ubuntu.gpg] http://cran.rstudio.com/bin/linux/ubuntu jammy-cran40/" > /etc/apt/sources.list.d/cran_ubuntu.list'`
    * Get the list of packages provided by this new repository `sudo apt update`
 2. Now add the necessary base packages for R:
    * R-base package `apt -y install r-base`
    * Other system dependencies `apt -y install libcurl4-gnutls-dev libxml2-dev libssl-dev libudunits2-dev`
    * The [gdal](https://en.wikipedia.org/wiki/GDAL) libraries `apt -y install gdal-bin libgdal-dev`
 3. Finally, install R-Studio Server
    * Get the package `wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2022.12.0-353-amd64.deb`
    * Manually install the package `sudo dpkg -i rstudio-server-2022.12.0-353-amd64.deb`


## Installation R-Shiny Server

In order to run R-Shiny server, it is necessary to get it, install it and configure it properly:
 1. Get and install the package
    * Get the R-Shiny server package: `wget https://download3.rstudio.org/ubuntu-18.04/x86_64/shiny-server-1.5.20.1002-amd64.deb`
    * Install the package: `sudo dpkg -i shiny-server-1.5.20.1002-amd64.deb`
 2. Prepare a new group for R-Shiny apps
    * Create a new group for *R-Shiny* apps: `sudo groupadd shiny-apps`
    * Add the existing user *shiny* to this new group: `sudo usermod -aG shiny-apps shiny`
    * Add the user that will run *R-Shiny* to this new group: `sudo usermod -aG shiny-apps ${USER}`
 3. Create a directory for R-Shiny apps and set the proper permissions
    * Create the directory `sudo mkdir -f /srv/shiny-server`
    * Set ownership of the directory: `sudo chown -R ${USER}:shiny-apps /srv/shiny-server`
    * Set permissions: `sudo chmod o-w /srv/shiny-server; sudo chmod g+w /srv/shiny-server`

## Configure WWCS Applications 

* Inside the configuration file 'config.yaml' different parameters for the WWCS application are defined. It is important to define these first before running the installation script since topographic information will be dowloaded according this information. 

* Define in the installer script 'setup_wwcs.sh' the services you want to deploy and under which user the crontabs shall be executed. The retrieval of ECMWF data can not be done by the root. 

* The installer currently requires a folder containing the MeteoSwiss weather icons. These can not be shared through the git repository and have to be copied manually to the installation folder. A future version should use an open-source solution for this. 

## Deploy WWCS Applications 

The installation requires running an insaller script as root. 

```
sudo chmod a+x setup_wwcs.sh
sudo ./setup_wwcs.sh

```

The scripts performs the following tasks: 

- Deployment of applications for shiny-server
- Install required R and Python libraries
- Setup the ECMWF Python API with access token
- Install CRON-Tabs to automatically prepare the data

Installing all the packages will take considerable time and requires a minimum of 8 GB of RAM to process the topographic indices. After the installation, the script "cronjob_emos.sh" will download the forecast information. By default this will retrive the forecast information of the last 30 days which may take multiple days to retrieve to the ECMWF queuing system. You have to check if all cronjobs run through without an error to ensure that the individual service can run. 

## Nginx page forwarding for direct access

To access the applications through a direct address the nginx configuration as stored in the ServerSetup folder (wwcs.conf) has to be deployed. This configuration includes the direct access to all applications. 

    * Deploy nginx configuration `cp wwcs/ServerSetup/nginx/wwcs.conf /etc/nginx/conf.d/`
    * Restart nginx server: `sudo systemctl restart nginx`

## (for virtualized systems) Port forwarding 

The following ports have to forwarded for shiny-server to access the webapplications. The forwarding of the rstudio-server is only needed if you work with it. 

    * Port forwarding for shiny-server: `VBoxManage modifyvm "{VM_name}" --natpf1 "ssh,tcp,,3838,,3838"`
    * Port forwarding for rstudio-server: `VBoxManage modifyvm "{VM_name}" --natpf1 "ssh,tcp,,7878,,7878"`


