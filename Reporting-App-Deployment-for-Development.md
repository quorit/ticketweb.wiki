To deploy the Reporting App in development mode, you can follow these steps:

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