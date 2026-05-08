To deploy the auth system for development purposes, you can follow these steps:

### Prepare a production environment

If you haven't done so already, make sure that a production environment is prepared. Instructions on how to do that are [here](Setting-up-a-production-environment)

### Fetch the python wheel from git hub

```bash
cd /tmp
wget https://github.com/quorit/ticketweb/releases/download/<version_code>/ticketweb_authsystem_server_waltonm-0.0.1-py3-none-any.whl
```

### Promote yourself to the root user
```bash
sudo -s
```

### install the python module in the Python virtual environment you created earlier




```bash
ticketweb-devel-install-pymod-authsystem
```

### Run the auth system installer

```bash
ticketweb-authsystem-install
```


### Create the database schema installer.

```
$TICKETWEB_DEVEL_VENV_ROOT/ticketweb-authsystem-mk-db-installer > /tmp/authsystem-installer.sh
```

After running this you will have created the script called _/tmp/authsystem-db-schema-installer.sh_. 

### Run the schema installer

You have to run this script on whichever system your db resides. If it's on a remote system, you will have to copy it over first. If it's on the same system as your development environment, the command will then be as follows:

```bash
bash /tmp/authsystem-db-schema-installer.sh <db_name>
```

### Edit the front and back end configuration files, _\<build root path\>/etc/loginportal/config.json5_

The files each have instructions inside of it.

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