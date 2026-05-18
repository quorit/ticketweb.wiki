To deploy the Reporting App in development mode, you can follow these steps:

### Prepare the development environment
Setting-up-the-development-environment
If haven't done so already, make sure that the development environment is prepared. Instructions on how to do that are [here](Setting-up-the-development-environment)


### Ensure that the auth system is installed and deployed
If you have not already deployed the auth system, you should deploy it now. You can deploy it in either production mode or development mode. In general, it probably makes sense to deploy it in development mode since you may wish to make changes to the auth system when you develop the apps. (For instance you may want to extend the auth system to check that a user belongs to certain active directory groups before giving out certain tokens). Instructions for deploying the auth system are found [here](Auth-System-Deployment). If you have deployed the auth system in production mode, it can be installed in a completely different Python virtual environment from the one you are using for developing. How to deploy the auth system is described [here](Auth-System-Deployment).

### Optionally deploy the Mock login portal
If you have not already deployed the mock login portal, then you may wish to deploy it now. The app can be used with Microsoft portal or with the mock login portal. Since the app is being deployed in development mode, it may save you some time to use the mock portal for mock-authenticating. If you are using the mock login portal you should probably deploy it in production mode, since you (likely) won't be developing it. Instructions for deploying the mock portal are found [here](Mock-Login-Portal-Deployment).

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
pip install pip-system-certs
```


### install the python module

```bash
ticketweb-devel-install-pymod-app-reporting
```

### Run the app installer

```bash
ticketweb-apps-reporting-install
```


### Edit the configuration files

There are two configuration files, one for the front end and one for the back end. You will need to edit both. The two files are, respectively:

  1. <build root path\>/etc/apps/reporting/frontend-config.json5
  2. <build root path\>/etc/apps/reporting/server-config.json5

The files both have instructions inside of them.

### Deactivate the virtual environment

```
deactivate
```

### Register the app with the auth system
See [here](App-Registration) for instructions on how to do that. When registering, the name of the app should be _reporting_


### Run the back-end server in development mode

Open a new terminal window, and then inside the new window run the following command:

```bash
ticketweb-devel-apps-reporting-api-serve
```

### Build the front end and run the front end development server.

Open a new terminal window, and then inside the new window, run the following command:

```bash
ticketweb-devel-apps-reporting-frontend-serve
```
