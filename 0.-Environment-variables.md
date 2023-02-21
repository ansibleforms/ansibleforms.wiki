Ansible Forms can be tuned in 2 ways :  
* Environment variables
* Integrated database settings

Environment variables are variables that can be setting during the setup of the application.  
They are stored on the underlying solution (Docker, Kubernetes, PM2, ...)  
  
Each solution has a way op passing a number of variables to the application.  
  
Examples are :
* Enable HTTPS
* HTPP Port number
* Database connection settings (required !)
* Security settings
* ...
  
Most of the environment variables are optional and have built-in defaults, but a few are mandatory (database connection)

These are the environment variables required for the AnsibleForms node.js application
```ini
# default node variables
# PORT=8443
# HTTPS=1
# HTTPS_KEY=/srv/apps/ansibleforms/server/persistent/certificates/key.pem
# HTTPS_CERT=/srv/apps/ansibleforms/server/persistent/certificates/cert.pem

# path of the forms.yaml file, best is to put this on a persistent volume
# so it can be externalized in case this app is containerized
# FORMS_PATH=/srv/apps/ansibleforms/server/persistent/forms.yaml

# When saving forms in the designer, backups are made, you can choose where they are save and how long they are kept
# FORMS_BACKUP_PATH=/srv/apps/ansibleforms/server/persistent/forms_backup
# OLD_BACKUP_DAYS=60

# The azure oAuth2 login uri, should be static, but in case if ever changes
# AZURE_OAUTH2_LOGIN_URI=https://login.microsoftonline.com
# AZURE_GRAPH_URI=https://graph.micrsoft.com

# enable/disable the designer
# SHOW_DESIGNER=1

# logging setting
# options are error,warn,notice,info,debug
# LOG_LEVEL=notice
# LOG_PATH=/srv/apps/ansibleforms/server/persistent/logs
# LOG_CONSOLE_LEVEL=debug
# LOG_SYSLOG_HOST=172.16.0.1
# LOG_SYSLOG_LEVEL=debug
# LOG_SYSLOG_PORT=514
# LOG_SYSLOG_PROTOCOL=udp4,
# LOG_SYSLOG_PATH=/dev/log
# LOG_SYSLOG_SOURCE=localhost
# LOG_SYSLOG_TYPE=BSD
# LOG_SYSLOG_APPNAME=AnsibleForms

# LOG_COLOR_INFO=\x1b[32m    = white
# LOG_COLOR_ERROR=\x1b[31m   = red
# LOG_COLOR_WARN=\x1b[33m    = yellow
# LOG_COLOR_NOTICE=\x1b[37m  = green
# LOG_COLOR_DEBUG=\x1b[36m   = cyan

# secure api with Json Web Tokens using token secret
# ACCESS_TOKEN_SECRET=MyAccessTokenSecret
# ACCESS_TOKEN_EXPIRATION=5m
# ACCESS_TOKEN_REFRESH_EXPIRATION=72h

# set user's home directory (used to store sshkey /.ssh/id_rsa, will default to os homedir path)
# HOME_PATH=/root
# HOME_PATH=/home/me

# set git repo root directory
# REPO_PATH=/srv/apps/ansibleforms/server/persistent/repositories

# connect to local ansible
# ANSIBLE_PATH=/srv/apps/ansibleforms/server/persistent/playbooks

# the encryption secret for database encryption (recommended !)
# ENCRYPTION_SECRET=vOVH6sdmpNWjRRIqCc7rdxs01lwHzfr3

# database connection for local user authentication (mandatory !)
DB_HOST=192.168.0.1
DB_USER=root
DB_PASSWORD=MyPassword
```
