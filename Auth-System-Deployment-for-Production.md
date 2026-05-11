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

### install the python dependencies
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


### install the python module in the Python virtual environment you created earlier

pip install /tmp/ticketweb_authsystem_server_waltonm-<version_code>-py3-none-any.whl

```bash
ticketweb-devel-install-pymod-authsystem
```

### Activate the virtual environment.

```
source <venv_root>/bin/activate
```

### Run the auth system installer

```bash
ticketweb-authsystem-install
```


### Create the database schema installer.

```bash
ticketweb-authsystem-mk-db-installer > /tmp/authsystem-installer.sh
```

### Deactivate the virtual environemtn

```bash
deactivate
```

After running this you will have created the script called _/tmp/authsystem-db-schema-installer.sh_. 

### Run the schema installer

You have to run this script on whichever system your db resides. If it's on a remote system, you will have to copy it over first. If it's on the same system as your development environment, the command will then be as follows:

```bash
bash /tmp/authsystem-db-schema-installer.sh <db_name>
```

### Edit the configuration file, _\<build root path\>/etc/authsystem/config.json5_

The file has instructions inside of it.

### Run the server in development mode

First open a new terminal window, and then inside the new window run the following command

```bash
ticketweb-devel-authsystem-api-serve
```

### Run the prune sessions log-monitoring script:

To do this you should first open a new terminal. In the new terminal run this command:

```
ticketweb-devel-authsystem-prunesessions-job
```