To deploy the auth system for development purposes, you can follow these steps:

### Prepare a production environment

If you haven't done so already, make sure that a production environment is prepared. Instructions on how to do that are [here](Setting-up-a-production-environment)

### Fetch the python wheel from git hub

```bash
cd /tmp
wget https://github.com/quorit/ticketweb/releases/download/<version_code>/ticketweb_authsystem_server_waltonm-<version_code>-py3-none-any.whl
```

### Promote yourself to the root user
```bash
sudo -s
```
### Activate the virtual environment you will be using

```bash
source <venv_root>/bin/activate
```

### install the python dependencies in your deployment virtual environment.
```bash
pip install cryptography
pip install falcon
pip install gunicorn
pip install json5
pip install pschopg2
pip install pyjson5
pip install pyJWT
pip install requests
pip install requests-toolbelt


### install the python module in the Python virtual environment

pip install /tmp/ticketweb_authsystem_server_waltonm-<version_code>-py3-none-any.whl

```bash
ticketweb-devel-install-pymod-authsystem
```

### Run the auth system installer

```bash
ticketweb-authsystem-install
```


### Create the database schema installer.

```bash
ticketweb-authsystem-mk-db-installer > /tmp/authsystem-installer.sh
```


After running this you will have created the script called _/tmp/authsystem-db-schema-installer.sh_. 

### Run the schema installer

You have to run this script on whichever system your db resides. If it's on a remote system, you will have to copy it over first. If it's on the same system as your development environment, the command will then be as follows:

```bash
bash /tmp/authsystem-db-schema-installer.sh <db_name>
```

### Edit the configuration file, _\<build root path\>/etc/authsystem/config.json5_

The file has instructions inside of it.

### Reload systemd unit files

```bash
systemctl daemon-reload
```

### Enable the systemd authsystem server service.

```bash
systemctl enable ticketweb-authsystem-server@<build_id>.service
```

<build_id> is the build id that you chose when you created your Python virtual environment.

### Enable the systemd authsystem prune sessions timer.

```bash
systemctl enable ticketweb-authsystem-prunesessions@<build_id>.timer
```

### start the systemd authsystem server service.

```bash
systemctl start ticketweb-authsystem-server@<build_id>.service
```

### Modify your web server configuration

   1. Generage the example fragment
      ```bash
      ticketweb-authsystem-gen-apache-config-fragment
      ```
   2. Examine the fragment and use it as a guide for modifying your apache configuration.

Note that although httpd servers besides Apache can be used, there are no scripts available to generate configuration settings for them at present. If you want to use another server besides Apache, you will have to translate. 

### dectivate the virtual environment

```bash
deactivate
```



### Restart your web server

```bash
systemctl restart httpd
```
