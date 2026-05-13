To deploy the auth system for development purposes, you can follow these steps:

### Prepare the development environment
Setting-up-the-development-environment
If haven't done so already, make sure that the development environment is prepared. Instructions on how to do that are [here](Setting-up-the-development-environment)

### Activate the virtual environment

source "$TICKETWEB_DEVEL_VENV_ROOT/bin/activate"

### install the python dependencies in the virtual environment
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

### install the python module

```bash
ticketweb-devel-install-pymod-authsystem
```

### Run the auth system installer

```bash
ticketweb-authsystem-install
```

### Create the database schema installer.

```
ticketweb-authsystem-mk-db-installer > /tmp/authsystem-installer.sh
```

After running this you will have created the script called _/tmp/authsystem-db-schema-installer.sh_. 

### Deactivate the virtual environment

```
deactivate
```


### Run the db schema installer

You have to run this script on whichever system your db resides. If it's on a remote system, you will have to copy it over first. If it's on the same system as your development environment, the command will then be as follows:

```bash
bash /tmp/authsystem-db-schema-installer.sh <db_name>
```

### Edit the configuration file, _\<build root path\>/etc/authsystem/config.json5_

The file has instructions inside of it.

### Run the server in development mode


### Reload local systemd unit files

```bash
systemctl --user daemon-reload
```

First open a new terminal window, and then inside the new window run the following command

```bash
ticketweb-devel-authsystem-api-serve
```

### Run the prune sessions log-monitoring script:

To do this you should first open a new terminal. In the new terminal run this command:

```
ticketweb-devel-authsystem-prunesessions-job
```