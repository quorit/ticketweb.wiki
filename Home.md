The ticketweb is a system of interconnected components comprised by an authentication system and multiple applications.

## Design

An overview of the design of the entire system can be found [here](Ticketweb-System-Design).


## Installation

Unfortunately this software can only be developed and deployed on Linux now, and, although it wouldn't be absolutely impossible to use Windows for the purpose, the work involved would be too great, because the software now depends on Linux installation scripts and systemd unit files.

You can install any component in either development or production mode. If you are going to install any component in development mode, you must first set up the development environment.

### Setting up the ticketweb development environment

If you are installing any of the components for development purposes, you will want to set up the development environment. Instructions on how do that are [here](Setting-up-the-development-environment).

## Component installation

The following is a list of links to pages with instructions for installing each of the components:

 * [Auth system](Auth-System-Deployment)
 * Mock login portal (for use with development)
 * Applications



## Authsystem deployment

To deploy the auth system for development purposes, you can follow these steps:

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
$TICKETWEB_DEVEL_VENV_ROOT/ticketweb-authsystem-mk-db-installer > /tmp/authsystem-installer.sh
```

After running this you will have created the script called _/tmp/authsystem-db-schema-installer.sh_. 

### Run the schema installer

You have to run this script on whichever system your db resides. If it's on a remote system, you will have to copy it over first. If it's on the same system as your development environment, the command will then be as follows:

```bash
bash /tmp/authsystem-db-schema-installer.sh <db_name>
```

### Edit the front and back end configuration files, _\<build root path\>/etc/loginportal/config.json5_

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

## Installing the mock portal

A mock login portal is available for use with development, but you can develop with the Microsoft portal too, if you don't mind the hassle of setting it up only for that purpose. Even though the mock portal is only meant to be used in development mode, it can be installed either in development or production mode. Paradoxically, it may make more sense to install it in production mode even if it's only being used for development purposes. This is because you likely won't be developing the mock portal. Instead you will just be using it as a utility. 

Instructions on how to install it in production mode are provided elsewhere in this wiki. This section of the wiki tells you how to install it in development mode.

### install the python module

```bash
ticketweb-devel-install-pymod-loginportal
```

### Run the loginportal installer

```bash
ticketweb-loginportal-install
```

### Edit the configuration file, _\<build root path\>/etc/authsystem/config.json5_

The file has instructions inside of it.



* Install the auth system from the 

Instructions on how to deploy the authsystem for development in the `"$TICKETWEB_DEVEL"/python-venv` virtual environment can be found [here](it:internal:ticketweb:auth_system:development).

Instructions on how to deploy the authsystem for production (in any python virtual environment) can be found [here](it:internal:ticketweb:auth_system:production).

### Applications

| Application server id | Summary |
| :--- | :--- |
| [reporting](it:internal:ticketweb:applications:reporting:start) | Web forms for the UAR/OUR reporting team |