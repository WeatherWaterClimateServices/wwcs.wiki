Here are the steps to install the server side components on a fresh *Ubuntu22.10 server* install.

# Database, web server and php

# Apache configuration

## Credentials
The database credentials are not hard-coded but saved as environment variables in Apache's *envvars* file:
```
## Credentials for the WWCS service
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
export WWCS_username="XXX"; export WWCS_passwd="XXX"; /usr/bin/php -f /var/www/htdocs/wwcs/www/parse_data.php
```
# Nginx configuration
to do... see https://serverfault.com/questions/448982/how-to-pass-custom-parameters-to-php-from-nginx
