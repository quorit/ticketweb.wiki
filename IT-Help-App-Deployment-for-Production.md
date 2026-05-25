To deploy the IT Help App for development purposes, you can follow these steps:

### Install NVM and node locally

If you have not done so, you must install NVM (Node Version Manager) locally (i.e. not as root). Instructions for how to do that are [here](https://github.com/nvm-sh/nvm#installing-and-updating).

You must also install node locally. *It is not a good idea to install node as root*, because node packages could potentially have trojan horses inside of them. For instructions on how to install node locally, set [here](https://github.com/nvm-sh/nvm#installing-and-updating).

### Prepare a production environment

If you haven't done so already, make sure that a production environment is prepared. Instructions on how to do that are [here](Setting-up-a-production-environment)


### Ensure that the auth system is installed and deployed
If you have not already deployed the auth system, you should deploy it now. You can deploy it in either production mode or development mode. In general, it probably makes sense to deploy it in production mode since the app is being installed in production mode. Since the app is being deployed in production mode it can, theoretically, be deployed in a completely different Python virtual environment from the one the auth system is installed in. How to deploy the auth system is described [here](Auth-System-Deployment).


### Install the Application Library
When installing an application in production mode, you need to install the application library first. If you have not already installed the application library, instructions on how to do this are available [here](AppLib-Production-Installation)


### Fetch the python wheel from git hub

```bash
cd /tmp
wget https://github.com/quorit/ticketweb/releases/download/<version_code>/ticketweb_apps_ithelp_waltonm-<version_code>-py3-none-any.whl
```

### Promote yourself to the root user
```bash
sudo -s
```
### Activate the virtual environment you will be using

```bash
source <venv_root>/bin/activate
```

### install the remaining python dependencies
```bash
pip install json5
pip install pschopg2
pip install pyjson5
```

### install the python module in the Python virtual environment you created earlier

```bash
pip install /tmp/ticketweb_apps_ithelp_waltonm-<version_code>-py3-none-any.whl
```

### Run the app installer

```bash
ticketweb-apps-ithelp-install
```

### Edit the configuration files

There are two configuration files, one for the front end and one for the back end. You will need to edit both. The two files are, respectively:

  1. <build root path\>/etc/apps/ithelp/frontend-config.json5
  2. <build root path\>/etc/apps/ithelp/server-config.json5

The files both have instructions inside of them.


### Build the front end.

```bash
ticketweb-loginportal-frontend-servebuild --non-root-user <your-user-id>
```
Here _<your-user-id>_ refers to your local user id (e.g. waltonm or liebanam). Your user id is needed because the command needs a non-system account for running node commands in. This is why you were told to install nmv and node earlier on in these instructions.


### Register the app with the auth system
See [here](App-Registration) for instructions on how to do that. When registering, the name of the app should be _ithelp_


### Reload systemd unit files
```bash
systemctl daemon-reload
```

### Enable the systemd IT help app backend server service.

```bash
systemctl enable ticketweb-apps-ithelp-server@<build_id>.service
```

<build_id> is the build id that you chose when you created your Python virtual environment.


### start the systemd IT help app backend server service.

```bash
systemctl start ticketweb-apps-reporting-server@<build_id>.service
```


### Modify your web server configuration

   1. Generage the example fragment
      ```bash
      ticketweb-apps-ithelp-gen-apache-config-fragment
      ```
   2. Examine the fragment and use it as a guide for modifying your apache configuration.

Note that although httpd servers besides Apache can be used, there are no scripts available to generate configuration settings for them at present. If you want to use another server besides Apache, you will have to translate. 

### Deactivate the virtual environment
```bash
deactivate
```


### Restart your web server

```bash
systemctl restart httpd
```
