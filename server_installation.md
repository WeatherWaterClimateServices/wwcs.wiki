Here are the steps to install the server side components. We use a debian installation (12) on the server. When performing the distribution installation, there is no need to install any server component as what is required will be installed later.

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
<summary>

If you want to enjoy a larger and more readable [console](https://en.wikipedia.org/wiki/Virtual_console), follow these steps!

</summary>

* as sudo, edit file `/etc/default/grub` and add the following configuration key `GRUB_GFXPAYLOAD_LINUX=1600x1200` (here in order to get a 1600x1200 screen size)
* update grub with `sudo update-grub` and reboot
* you can also change the console fonts with either:
  * `sudo dpkg-reconfigure console-setup` (then make sure the _UTF-8_ encoding is selected, then keep the default _Guess optimal character set_ and then select the font family and font size that you want)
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
<summary>

This only applies to virtualized systems, such as when running within [VirtualBox](https://www.virtualbox.org/)

</summary>
If running on VirtualBox (for example for testing), you have to configure port forwarding in order to be able to ssh to your virtual system. Depending on if your are using VirtualBox's GUI or from the command line, this is done differently. When running on Ubuntu you have to make sure that the native kernel for virtual machines is not running. Otherwise it has to be switched off with \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\`sudo rmmod kvm_intel kvm\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\`. To make sure that this change is permanent add "blacklist kvm-intel" to the following line to the file \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\` \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\`/etc/modprobe.d/blacklist.conf\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\`.

### From the Graphical User Interface:

1. Make sure the virtual system is not running (so shut it down if necessary with `sudo shutdown now`)
2. Port forwarding for ssh
   * select the system, click on _configuration_ \> _Network_. Then select the proper adapter (most probably _Adapter 1_). Edit the advanced setting _Advanced_ \> _Port Forwarding_ and add a new forwarding rule such as "_ssh | TCP | 127.0.0.1 | 2222 | 10.0.2.15 | 22_" in order to forward all connections on localhost port 2222 to port 22 of the virtual host 10.0.2.15 (this IP is the virtual host ip that you can find by running `ip a` in its console)
   * now you can ssh to the virtual host with \`ssh {username}@localhost -p 2222
3. Port forwarding for the web server
   * select the system, click on _configuration_ \> _Network_. Then select the proper adapter (most probably _Adapter 1_). Edit the advanced setting _Advanced_ \> _Port Forwarding_ and add a new forwarding rule such as "_http | TCP | 127.0.0.1 | 8080 | 10.0.2.15 | 80_" in order to forward all connections on localhost port 8080 to port 80 of the virtual host 10.0.2.15 (this IP is the virtual host ip that you can find by running `ip a` in its console)
   * add another similar entry for https: "_https | TCP | 127.0.0.1 | 4430 | 10.0.2.15 | 443_"
   * now you can connect to the web server (when it runs!) by giving the [_http://localhost:8080_](http://localhost:8080) url in your browser navigation bar (as well as [_https://localhost:4430_](https://localhost:4430) for the https version)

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
   * now you can connect to the web server (when it runs!) by giving the [_http://localhost:8080_](http://localhost:8080) url in your browser navigation bar (as well as [_https://localhost:4430_](https://localhost:4430) for the https version)
4. Please note that you can also save a VM current state with `vboxmanage export "{VM_name}" -o {VM_name}.ova`, import a saved backup with `vboxmanage import {VM_name}.ova` and much more command line options described in the [official documentation](https://www.oracle.com/technical-resources/articles/it-infrastructure/admin-manage-vbox-cli.html)
5. Increase network adapter speed: `VBoxManage bandwidthctl "{VM_name}" add "NetworkGroup" --type network --limit 1000` and `VBoxManage modifyvm "{VM_name}" --nicbandwidthgroup1 "NetworkGroup"`

### Port forwarding on the host system

Linux does not allow non-privileged users run processes on ports \< 1024. This means that you can not forward port 80 (for http) of the guest VM to port 80 of the host. One way to walk around this problem is to redirect traffic (here with [iptables](https://www.frozentux.net/documents/iptables-tutorial/) firewall rules) from the host port 80 to the host port 8080 that itself is forwarded to port 80 of the guest. The same also applies to port 443 (for https).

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

1. Redirect http traffic (as _root_ or _sudo_)
   * Redirect all incoming traffic on all public interfaces from port 80 to port 8080 `iptables -A PREROUTING -t nat -p tcp --dport 80 -j REDIRECT --to-port 8080`
   * Redirect all localhost traffic from port 80 to port 8080 `iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 80 -j REDIRECT --to-ports 8080`
   * Optional rule: redirect all localhost traffic directed to the public IP (or hostname) of the service `iptables -t nat -I OUTPUT -p tcp -d {hostname.ch} --dport 80 -j REDIRECT --to-ports 8080`
2. Redirect https traffic (as _root_ or _sudo_)
   * Redirect all incoming traffic on all public interfaces from port 443 to port 4430 `iptables -A PREROUTING -t nat -p tcp --dport 443 -j REDIRECT --to-port 4430`
   * Redirect all localhost traffic from port 443 to port 4430 `iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-ports 4430`
   * Optional rule: redirect all localhost traffic directed to the public IP (or hostname) of the service `iptables -t nat -I OUTPUT -p tcp -d {hostname.ch} --dport 443 -j REDIRECT --to-ports 4430`
3. Make these rules persitent
   * Install _iptables-persistent_ with `sudo apt install iptables-persistent`
   * Update persistent iptables with new rules: `sudo iptables-save > /etc/iptables/rules.v4` (for IPv4) or `sudo ip6tables-save > /etc/iptables/rules.v6` (for IPv6)

### Autostart at boot

To automatically start the virtual machine when the server boots, add the `/etc/systemd/system/vbox_wwcs.service` service file. The contents of this file are available as well in the repo, in `ServerSetup/systemd/vbox_wwcs.service`.

Then, to start/stop the virtual machine with systemd:

```
systemctl start vbox_wwcs
systemctl stop vbox_wwcs
```

To enable the service so it runs at boot:

```
systemctl enable vbox_wwcs
```

</details>

## Setting locale
Make sure that the correct encoding is installed and activated.
```
sudo dpkg-reconfigure locales
```
to select en_US.UTF-8 as default.
Verify that, for user wwcs (see below), `locale -a` confirms availability of UTF-8 encoding. After any change, logout/login.

## Setting the timezone
The server should run in local time, which in our experience has eased the understanding (and troubleshooting) of certain timings substantially. Note that the stations submit their data with timestamps in local time. You can query the available timezone labels by
```
timedatectl list-timezones
```
and then set the timezone, e.g. for Asia/Dushanbe, by
```
sudo timedatectl set-timezone Asia/Dushanbe
```
If already running, restart mariadb, to reset a potentially differently set timezone:
```
sudo systemctl restart mariadb.service
```

## Securing ssh access & user setup

By default, ssh authenticates users by logins and passwords. This leaves it open to [dictionary attacks](https://en.wikipedia.org/wiki/Dictionary_attack) (although if the logins/passwords are reasonably safe, it should still offer a good security). In order to get very high security, it is recommended to disable passwords authentication and only rely on [public/private keys](https://en.wikipedia.org/wiki/Public-key_cryptography). Helpful links: [initial server setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu) and [disabling password authentication](https://docs.digitalocean.com/support/i-lost-the-ssh-key-for-my-droplet/)

1. Setup the public keys of the users who should have ssh access
   * get the public keys of the users who need to be able to login
   * in the user's home directory, create a _.ssh_ directory belonging to that user with permissions 700 `mkdir .ssh; chmod 700 .ssh`
   * in this directory, create a file named _authorized_keys_ with permissions 600 `cd .ssh; touch authorized_keys; chmod 600 authorized_keys`
   * append all public keys of users who should be able to login with this username `cat {public key file} >> authorized_keys`
   * make sure the _.ssh_ directory and all its content belong to the target username! If not, do `cd {user home}; chown {username}:{groupname} .ssh -R`
2. Configure the ssh daemon to only accept key-based authentication
   * edit (as sudo) the file _/etc/ssh/sshd_config_ and uncomment the line _#PasswordAuthentication yes_ and set it to _no_ so it becomes `PasswordAuthentication no`. If there is another entry at the end of the file that reads _PasswordAuthentication yes_, delete it.
   * restart the ssh dameon `sudo systemctl restart sshd`
3. The different processes and applications will run under a general shared user called _wwcs_. You as an administrator of the server will be a normal user who is part of the sudo group, but the shared _wwcs_ user is not. Add this user: `sudo useradd wwcs -m -s /bin/bash`. Whenever you perform non-root setup steps, change to this user account by `sudo su - wwcs`. To leave the wwcs user, use `exit`.

# Database and Web Server

## Cloning the project repository

In order to manage all files necessary for the project (including example system configuration files), we rely on our [gitlab forge](https://github.com/WeatherWaterClimateServices/wwcs). So first, you have to clone the repository somewhere and then copy the files at the right location for the operational deployment.

* install git if needed (it should already be there) `sudo apt install git`
* change to the wwcs user: `sudo su - wwcs`
* within the wwcs home, clone the repository: `git clone https://github.com/WeatherWaterClimateServices/wwcs`

Note that this is a pull-only clone. The _wwcs_ user is not expected to develop and push to the repository.

## Nginx configuration

Nginx must first be installed and then configured:

1. Install nginx `sudo apt install nginx`
2. Configure the general nginx settings in _/etc/nginx/nginx.conf_
   * in the _http_ section, add the following keys after _tcp_nopush on;_
     * `tcp_nodelay on;`
     * `keepalive_timeout 65;`
3. Configure the wwcs site
   * copy the site configuration file from the repository `sudo cp /home/wwcs/wwcs/ServerSetup/nginx/wwcs.conf /etc/nginx/conf.d`
   * edit the line with _server_name_ to contain your server name (if using a bare IP, see below on self signed SSL certificates)
   * delete the default site that has been automatically created when installing nginx: `sudo rm /etc/nginx/sites-enabled/default`
   * test the configuration file with `sudo nginx -t`
   * restart nginx to take it into account `sudo systemctl restart nginx`
   * make sure that no firewall blocks nginx. Run `sudo ufw status` to test. Run `sudo ufw allow 'Nginx Full'` if needed.
   * if you later want to disable this site configuration file, simply change its extension such as `sudo mv wwcs.conf wwcs.dis`
   * Please note that on Debian derivatives, there are two additional sub-directories: _sites-available_ and _sites-enabled_. This is Debian's try to make Nginx's configuration more similar to Apache's. As this is not Nginx's native way of doing things and therefore could even get dropped in future releases, this is not the way we configure Nginx here.

## MySQL configuration

The database engine that we use is [MariaDB](https://mariadb.org/), a fork of MySQL.

1. Install MariaDB
   * install mariadb-server: `sudo apt install mariadb-server`
   * secure the database: run `sudo mysql_secure_installation` and answer the questions (if you set a root password, do not forget to write it down somewhere!). (on debian 13, this script is provided by `sudo apt install mariadb-client-compat`) **If you don't set a password for root, you can either ommit the -p option in the commands below or simply hit Enter when prompted for the password.**
   * install automysqlbackup: `sudo apt install automysqlbackup`. This automatically configures daily, weekly and monthly backups of the DB, which are found under `/var/lib/automysqlbackup`. Set its parameters in this file: `/etc/default/automysqlbackup`. If you are short of disk space you may want to disable monthly backups by setting DOMONTHLY=0 (which still gives you weekly updates of the past 5 weeks).

2. Create a view command for the Machines table so that it automatically concatenates the different loggers that have been operating on a specific site. login as root to do the below: `sudo su` (when done, exit by `exit`)
   * Log into the db as root: `mysql -u root`; then install the view v_machineobs `use Machines; CREATE OR REPLACE VIEW v_machineobs AS SELECT D.siteID, S.* FROM MachineObs S INNER JOIN MachineAtSite D ON D.loggerID = S.loggerID AND S.timestamp >= COALESCE(D.startDate, now()) AND S.timestamp <= COALESCE(D.endDate, now());`
   * `exit` from the root account back to your normal user

3. Create the databases and users; login as root to do the below: `sudo su` (when done, exit by `exit`)
   * create the _wwcs_ mysql-user: `mysql -u root -p -e "CREATE USER 'wwcs'@'localhost' IDENTIFIED BY '{your wwcs password}';"`
   * create the databases with `mysql -u root -p < 0000_init.sql` (from the ServerSetup/MySQL folder), applying the database updates available in the same folder, in order: `mysql -u root -p < 0001_climavue50.sql` etc. if available. Alternatively, use the script `createdb.sh` from ServerSetup/MySQL (documented in the [README](https://github.com/WeatherWaterClimateServices/wwcs/tree/main/ServerSetup/MySQL#readme) therein).
   * create the _observer_ user: `mysql -u root -p -e "CREATE USER 'observer'@'localhost' IDENTIFIED BY 'XXX-YOUR-PASSWORD-XXX';"` (this _observer_ has read-only access and is used when no write access is needed)
   * grant the necessary privileges to the _wwcs_ user on the different databases with read/write access:
   * `mysql -u root -p -e "GRANT INSERT, UPDATE, DELETE, SELECT on Machines.* TO 'wwcs'@'localhost' WITH GRANT OPTION;"`
   * `mysql -u root -p -e "GRANT INSERT, UPDATE, DELETE, SELECT on SitesHumans.* TO 'wwcs'@'localhost' WITH GRANT OPTION;"` 
   * `mysql -u root -p -e "GRANT INSERT, UPDATE, DELETE, SELECT on WWCServices.* TO 'wwcs'@'localhost' WITH GRANT OPTION;"`
   * `mysql -u root -p -e "GRANT INSERT, UPDATE, DELETE, SELECT on Humans.* TO 'wwcs'@'localhost' WITH GRANT OPTION;"`
   * `exit` from the root account back to your normal user

4. You can check that everything went well by running (e.g., for the Machines database): `mysql Machines -u wwcs -p -e 'show tables;'` (you will be prompted for the _wwcs_ user database password)

Please note that all database commands that are given here assume that it is possible to connect to the database without password from the local system (going through socket). If this is not the case, add the _-p_ option that will then prompt you for your database password.

<details>
<summary>Migrating data from an existing WWCS database</summary>

This relies on the [Mysqldump](https://simplebackups.com/blog/the-complete-mysqldump-guide-with-examples/) utility that is normally installed with mysql / mariadb. 

Ideally the structure of the DB and its tables are identical on the old and new host (at least the latter shall be consistent with the sql-instructions given above). The export/import instructions in the following contain drop statements which overwrite the structure on the new host. To restore the intended structure, apply the relevant sql-migration files after the import.

On the old host, as your normal user
1. If existing, shut down all processes (apps, APIs) which interact with the DB (nginx, shiny-server, api_station, api_wwcs, irrigationbot):`sudo systemctl stop ...` and deactivate all relevant cronjobs.
2. Dump all databases to your home directory:
```
cd ~
mysqldump -u wwcs -p --skip-lock-tables --single-transaction --insert-ignore  --add-drop-database Machines | gzip > Machines.sql.gz
mysqldump -u wwcs -p --skip-lock-tables --single-transaction --insert-ignore  --add-drop-database SitesHumans | gzip > SitesHumans.sql.gz
mysqldump -u wwcs -p --skip-lock-tables --single-transaction --insert-ignore  --add-drop-database WWCServices | gzip > WWCServices.sql.gz
mysqldump -u wwcs -p --skip-lock-tables --single-transaction --insert-ignore  --add-drop-database Humans | gzip > Humans.sql.gz
```
3. log into the new host and copy these files to your home
```
scp old_host.org:*sql.gz ~
```
4. unpack and import on the new host
```
gunzip < Machines.sql.gz | sudo mysql -u root Machines
gunzip < SitesHumans.sql.gz | sudo mysql -u root SitesHumans
gunzip < WWCServices.sql.gz | sudo mysql -u root WWCServices
gunzip < Humans.sql.gz | sudo mysql -u root Humans
```
5. Apply the sql migrations (if necessary, i.e. if the database on the old host had a structure differing from the intended one on the new host)
```
cd /home/wwcs/wwcs/ServerSetup/MySQL
sudo mysql -u root < 00ii.sql [ii > 0]
```
Finally restart cronjobs, system jobs and verify their functioning.

If a 2nd migration of data becomes necessary, and in order to speed up the import, it can make sense to export/import only the more recent records in the larger Machine tables. All other databases and tables are small and can be exported/imported entirely without long waiting times. For the larger tables, you can use the following for the export (as normal user on the old host):
```
cd ~
mysqldump -u wwcs -p --skip-lock-tables --single-transaction --insert-ignore  --add-drop-database Machines MachineObs MachineObsRejected MachineObsSubmitted --where="received > '2025-09-11'" | gzip >> Machines_LargeTables.sql.gz
```
Then proceed with step 3.
</details>

<details>
<summary>Database size and memory configuration</summary>

As the database grows the performance may degrade. If there is enough memory it's good to configure MariaDB so the whole database fits into RAM.

We must know the size of our data, including the indexes. Example:

```
MariaDB [(none)]> SELECT SUM(data_length + index_length) / 1024 / 1024 AS "Size (MB)" FROM information_schema.TABLES;
+---------------+
| Size (MB)     |
+---------------+
| 2050.12500000 |
+---------------+
1 row in set (0.007 sec)
```

And the system's memory:

```
$ free -h
               total        used        free      shared  buff/cache   available
Mem:            19Gi       4.3Gi       4.8Gi        37Mi         9Gi        14Gi
Swap:          3.8Gi        52Mi       3.8Gi
```

In this example the database size is about 2GB, and the system has 19GB of RAM. Edit `/etc/mysql/mariadb.conf.d/50-server.cnf` and set `innodb_buffer_pool_size = 4G` (a value greater than the database size but smaller than the available memory); then restart MariaDB:

```
systemctl restart mariadb.service
```

Note that we don't use a dedicated server for the database, so we must leave enough memory for other processes.

</details>



## SSL configuration

The SSL certificate and configuration are provided by [Let's encrypt](https://letsencrypt.org/). This is managed by the [certbot](https://certbot.eff.org/) client. Note that you need a valid domain attached to your server for a proper SSL certificate to work. See below if you run on a bare IP.

**Whatever you do: make sure that your SSL configuration allows for TLS1.2 protocol connections! This is the version that the stations use for encryption!**

* In case you are running in a virtualized system, you have to either forward ports 80 and 443 to 80 and 443 (respectively) between the host and the guest or rely on DNS TXT record validation (see [Certbot manual](https://eff-certbot.readthedocs.io/en/stable/using.html) in the _Getting Certificates \> Manual_ section)
* Install certbot `sudo apt install certbot python3-certbot-nginx`
* Run certbot `sudo certbot` and answer the questions (allow it to configure all web hosts that are found)

Debian configuration includes a systemd timer and a cron file that both renew the certificates. This is redundant and adds clutter to the logs, so we comment out the cron job:

* Edit the `/etc/cron.d/certbot` file and comment out the job: `#0 */12 * * * [...]` The state of the timer can be verified with `systemctl status certbot.timer`

### self-signed certificate (bare IP server)
For testing purposes you may have a server which only has a static IP but no domain attached. In this case, you have to generate a self-signed certificate. See [here](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-on-debian-10) for instructions. The bare IP then goes into the configuration of nginx, and all lines with a comment to the effect "managed by certbot" must be removed.

## Deployment of Python APIs

A series of APIs are needed to manage the data transfer of the low-cost stations and to exchange the information of the WWC Services. The scripts are stored in the folder 'wwcs/API'.

A number of python libraries are required to operate the APIs. Fist, install 'python3', pip and venv and a few additional packages systemwide: `sudo apt install python3 python3-pip python3-venv gunicorn pkg-config python3-dev default-libmysqlclient-dev build-essential`

The APIs will run within a virtual environment of the _wwcs_ user. Create this environment (available within the venv folder within /home/wwcs) and install the dependencies into it:
```
sudo su - wwcs
python3 -m venv venv
source venv/bin/activate
pip install -U pip
pip install -r wwcs/requirements.txt
```
The password for the mysql-user wwcs is stored in an `.env` file at the following location:
```
sudo su - wwcs
cd /home/wwcs/wwcs/
```
In this directory, create/edit a file .env to become (don't touch the ENV=PROD; DB_USERNAME = username of the mariadb user (we recommend and use wwcs in this manual); DB_PASSWORD = password of that wwcs user for mariadb; SERVICE_PASSWORD = password to protect selected web applications which grant access to raw data; BOT_TOKEN, LANGUAGE, TIMEZONE = needed only for the irrigation bot; see [README](https://github.com/WeatherWaterClimateServices/wwcs/tree/main/WWCS/irrigation/telegramBot#readme))
```
# instruct the APIs to run in production mode
ENV=PROD

## login for the dabatase
DB_USERNAME=USERNAME (typically wwcs)
DB_PASSWORD=PASSWORD

# password used by several WWCS shiny applications
SERVICE_PASSWORD=PASSWORD

# Used by the Telegram bot
BOT_TOKEN=9999999999:AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
LANGUAGE=en
#TIMEZONE=Asia/Tashkent     # local timezone by default
```

This file is not committed, this way we avoid having the password in Git. It is loaded by the APIs using the dotenv package:

```
from dotenv import load_dotenv
load_dotenv()
```

After that, to deploy the APIs, follow the next steps:

* Copy the service files to the following path `sudo cp wwcs/ServerSetup/systemd/*service /etc/systemd/system`
* Start the services individually e.g. `sudo systemctl start api_station` and verify that it's has started properly `sudo systemctl status api_station`. Otherwise check if all required libraries are installed.
* Once the service is running call e.g. `sudo systemctl enable api_station` to ensure that the service starts automatically if the server is rebooted. Repeat the procedure for all required APIs.
* You can test e.g. the api_station by opening https://{your-url-or-IP}/post/test - should return and OK.


# Installation of WWCS applications

This repository includes a set of routines to automatically retrieve and post-process observation data from the WWCS database and ECMWF forecasts. The data is then post-processed using a Ensemble Model Output Statistics (EMOS) approach using linear prediction of the observations using different model fields. The post-processing is also done at locations where there is no station using the global EMOS approach (gEMOS) including geospatial indicators such as topographic position index (TPI). The methodology is the same as operated by MeteoSwiss and introduced in 2024.

Using the post-processed forecast a number of service applications are available: 1) A forecasting dashboard that shows the post-processed forecasts and weather icons on these locations, 2) A platform for early warning of heat and cold waves, 3) A irrigation scheduler for crops and 4) A platform to inform planting and harvesting of potatoes and wheat. All applications can be accessed through the main page \`your-url-or-IP/home'.

## Installation base packages for R

We want to install the r-base packages and a few additional libraries and finally [R-Studio Server](https://posit.co/products/open-source/rstudio-server/):

Follow these [instructions](https://posit.co/download/rstudio-server/):
   * R-base package `sudo apt -y install r-base`
   * Other system dependencies `sudo apt -y install libcurl4-gnutls-dev libxml2-dev libssl-dev libudunits2-dev`
   * The [gdal](https://en.wikipedia.org/wiki/GDAL) libraries `sudo apt -y install gdal-bin libgdal-dev`
Then for rstudio-server:
   * `sudo apt install gdebi-core`
   * `wget https://download2.rstudio.org/server/{distro}/amd64/rstudio-server-{date_and_version}-amd64.deb`
   * `sudo gdebi rstudio-server-{date_and_version}-amd64.deb`


## Installation R-Shiny Server
Follow these [instructions](https://posit.co/download/shiny-server/)

1. Get and install the package
   * Get the R-Shiny server package (it's the same for ubuntu and debian 12): `wget https://download3.rstudio.org/ubuntu-{distro}/x86_64/shiny-server-{date_and_version}-amd64.deb`
   * Debian 12: Install the package: `sudo gdebi shiny-server-{date_and_version}-amd64.deb`
2. Create a directory for R-Shiny apps
   * Create the directory `sudo mkdir -f /srv/shiny-server`
3. If you prefer, you can disable the timeout for shiny-applications. Edit `/etc/shiny-server/shiny-server.conf` to contain the line `app_idle_timeout 0;` in the `location / {...}` directive. 

## Install required all base libraries, R and Python packages

1. The following system libraries are required: `sudo apt install curl libudunits2-dev cdo netcdf-bin libeccodes-tools gdal-bin libgdal-dev libfontconfig1-dev libharfbuzz-dev libfribidi-dev` (give it a try; they are possibly already installed)
2. For the installation of R packages, log in as root from your home directory (to not start later with an inappropriate .Rprofile in the next step): `cd; sudo su`
   * Store the list of required R-packages into an enironment variable `packages=$(cat /home/wwcs/wwcs/WWCS/requirements_R.txt)`
   * `Rscript -e "options(HTTPUserAgent = sprintf( 'R/%s R (%s)', getRversion(), paste( getRversion(), R.version['platform'], R.version['arch'], R.version['os'] ))); options(repos = c(CRAN = 'https://packagemanager.posit.co/cran/__linux__/bookworm/latest')); install.packages(c($packages), destdir = '/usr/local/lib/R/site-library')"` (Note: bookworm is for debian 12; for debian 13, use trixie instead in CRAN link)


## Deploy WWCS Applications

The following steps deploy the shiny applications and prepare their external files

1. Link WWCS shiny applications folders (as root; `sudo su`)
   * Link wwcs projects to shiny-server folder. 
   ```
   for wwc in /home/wwcs/wwcs/WWCS/*/; do
       wwc=$(basename "$wwc")
      if [ -L /srv/shiny-server/$wwc ]; then
           rm /srv/shiny-server/$wwc
      fi
      ln -s /home/wwcs/wwcs/WWCS/$wwc /srv/shiny-server/$wwc
   done
   ``` 
2. After deploying the WWCS applications you need to specificy the configuration file **'config.yaml'** (owned by the wwcs user). There are several country-specific files in the parent directory /home/wwcs/wwcs/WWCS (for Tajikistan, Uzbekistan, Cambodia, list growing). Here different parameters for the WWCS application are defined and it is critical to set these first before running the following steps preparing the external data for the WWCS. You can either use one of these, or use them as a template to create your own. Give it a identifying name, **'config_myCountry.yaml'**. Then create a symbolic link of that file within the /home/wwcs/wwcs/WWCS directory
```
cd /home/wwcs/wwcs/WWCS
ln -s config_myCountry.yaml config.yaml
```
Note that you have to restart the shiny-server after an update to 'config.yaml':
```
sudo systemctl restart shiny-server.service
```
If you want to display the logo of the national hydromet agency, or any other lead partner, you can place it into the /home/wwcs/wwcs/WWCS/www directory. The filename of this logo must be 'logo_hydromet.png'. For several countries, the directory contains these logos already as 'logo_hydromet_myCountry.png'. You can use one of these by linking them to logo_hydromet.png (log in as wwcs user)
```
cd /home/wwcs/wwcs/WWCS/www
ln -s logo_hydromet_myCountry.png logo_hydromet.png
```
No restart of shiny-server is required if you only exchange the logos, but your webbrowser may need to have its cache cleared.

3. Prepare geographic boundary data for the defined country in 'config.yaml'. Create first the boundary and application folder `mkdir -p /home/wwcs/wwcs/WWCS/boundaries; mkdir -p /home/wwcs/wwcs/WWCS/dashboard/appdata`. Then run the preparation script 
```
cd /home/wwcs/wwcs/WWCS
Rscript -e "source('prepare_country_data.R')"`
```

4. Next, the digital elevation data (SRTM3) for the selected country has to be retrieved. This process will take considerable amount of time (several hours) and requires a minimum amount of 8 GB of RAM. Execute the following script to prepare the topographic descriptors (under the wwcs user) `cd /home/wwcs/wwcs/WWCS/ews/service/gEMOS/; chmod 777 prepare_topo_descriptors.py; /home/wwcs/venv/bin/python3 prepare_topo_descriptors.py`. This will ensure that the virtual environment is used for the libraries. Afterwords, if all went well: In the same folder, and still under the wwcs user, run the following preprocessing script: `Rscript gEMOS_preproc.R`. These two steps produce a set of static files, which become input into the gEMOS processing step. It is therefore also possible, if your server is of moderate resources (esp. RAM) to generate these static files elsewhere and transfer them to the right directory. Ultimately, only two files produced from these steps are required: preproc_train.rds and preproc_grid.rds, which must go into the /home/wwcs/wwcs/WWCS/dashboard/appdata/topotiles folder.

5. Further external files are the weather icons for the meteogram (currently those from MeteoSwiss hosted, but has to be removed if made public) Unzip these into the application data folder `unzip weather_icons.zip -d /home/wwcs/wwcs/WWCS/dashboard/appdata/`

6. Store ECMWF key in home directory (currently one from MeteoSwiss is required, can become obsolete if only the open-source channel is used in the future (can not be done as root). \``echo '{ "url" : "https://api.ecmwf.int/v1", "key" : "XXXXX", "email" : "XXXXX@YYYY.ch" }' > /home/wwcs/.ecmwfapirc`

7. Finally, the cronjobs to perform the automatic service calculations have to be installed, by running `crontab -e` under the wwcs user and installing the following lines. **Note:** The key process is the cronjob_emos, which is launched at an approximate time when the ECMWF predictions starting at 00:00 become available (around 8 am UTC). The hour when it should be launched would hence vary depending what the local time is. The following hours refer to the time zone "Asia/Dushanbe" - change according your time zoe.

   ```shell
   0 14 * * * /srv/shiny-server/dashboard/service/cronjob_emos.sh
   0 * * * * /srv/shiny-server/dashboard/service/cronjob_wwcs_data.sh
   0 1 * * * /srv/shiny-server/planting/service/cronjob_planting.sh 
   0 1 * * * /srv/shiny-server/harvest/service/cronjob_harvest.sh 
   0 */4 * * * /srv/shiny-server/harvest/service/noaa_star/cronjob_noaa_data.sh 
   0 1 * * *  /srv/shiny-server/irrigation/service/cronjob_irrigation.sh
   0 17 * * * /srv/shiny-server/ews/service/cronjob_ews.sh
   ```

After the installation, the script "cronjob_emos.sh" will download the forecast information. By default this will retrive the forecast information of the last 30 days which may take multiple days to retrieve to the ECMWF queuing system. You have to check if all cronjobs run through without an error to ensure that the individual service can run. **Note:** A useful and light weight tool to monitor the cronjobs is https://healthchecks.io/ which allows to add a ping to each cronjob and have an e-mail trigger as well as an overview page to manage the jobs.

## (for virtualized systems) Port forwarding

The following ports have to forwarded for shiny-server to access the webapplications. The forwarding of the rstudio-server is only needed if you work with it.

```
* Port forwarding for shiny-server: `VBoxManage modifyvm "{VM_name}" --natpf1 "ssh,tcp,,3838,,3838"`
* Port forwarding for rstudio-server: `VBoxManage modifyvm "{VM_name}" --natpf1 "ssh,tcp,,7878,,7878"`
```

## Updating the server after updates in the repository
* pull the repository in /home/wwcs/wwcs
* check that config.yaml is correct in /home/wwcs/wwcs/WWCS (as a link or physical file), and .env in /home/wwcs/wwcs
* rebuild virtual environments
* restart systemds: api_wwcs, api_station, irrigation_bot, shiny-server (required when changes to .Rprofile, .env or config.yaml)
* if changes to the DB structure were applied, re-create the view v_machineobs (see above under MySQL)