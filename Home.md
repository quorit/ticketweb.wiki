The ticketweb is a system of interconnected components comprised by an authentication system and multiple applications.

## Design

An overview of the design of the entire system can be found [here](Ticketweb-System-Design).


## Installation

Unfortunately this software can only be developed and deployed on Linux now, and, although it wouldn't be absolutely impossible to use Windows for the purpose, the work involved would be too great, because the software now depends on Linux installation scripts and systemd unit files.

You can install any component in either development or production mode. If you are going to install any component in development mode, you must first set up the development environment.

### Setting up the ticketweb development environment



The development environment can be on a remote computer (desktop or server), or it can be on a local desktop PC that you are logged into. In any case you will want a single development environment to work with, so if you use different desktops at different times, you can either designate one of them as your development machine, or make use of a server. If developing remotely, you will need to have ssh access to the development machine. On the development machine it's a good idea to have root privileges too, because generally only the root user can configure Postgresql and create new databases.

Three directores are needed for development of ticketweb components:
  1. The GitHub ticketweb repo dir
  2. The python virtual environment directory
  3. The build root.

#### Setting up the environment variables

Two environment variables should be set as follows:

| Directory | Environment variables
| -- | -- |
| Python virtual environment dir | TICKETWEB_DEVEL_VENV_ ROOT |
| Ticketweb repo dir | TICKETWEB_REPO_ROOT |

You will probably want to set them in your $HOME/.bashrc file. Make sure that the environment variables are set before continuing. You can start a new terminal to do that.


#### Setting up the repo dir

To set up the repo dir follow these steps:

  * Make sure that the repo dir exists.
    ```
    mkdir "$TICKETWEB_REPO_ROOT"
    ```
  * Clone the ticketweb repo into the directory.
    ```
    git clone git@github.com:quorit/ticketweb.git
    ```

#### Setting up the Python virtual environment

To set up the Python virtual environment follow these steps:
  * Make sure that the directory for the python virtual environment exists.
    ```bash
    mkdir "$TICKETWEB_DEVEL_VENV_ROOT"
    ```
  * Decide if you want to use _pyenv_ with your virtual environment. You can use _pyenv_ to fix the version of python inside your virtual environment. If you do this, your you will insulate your development environment against certain system upgrades (i.e. system upgrades that upgrade the system version of python). However it may be to your benefit not to do this, because the system version of Python will always be very up to date, and by *not* using _pyenv_ you will force you to always work with an up to date version of python when developing. How to set up and use _pyenv_ is outside the scope of this document.

  * Create the python virtual environment
  ```bash
  python -m venv "$TICKETWEB_DEVEL_VENV_ROOT"
  ```
  Note that this command may be slightly different if you are using _pyenv_ because, in that case, you will have to have some way of selecting which python version you will be using with the virtual environment.
  
  * Create the .env file in the root of your python virtual environment. This file should set the following two environment variables:
     1. BUILD_ROOT
     2. BUILD_ID

    _BUILD_ROOT_ refers to your build root directory. This directory is where configuration files are placed. In production mode it also has directories where built front end modules are placed. _BUILD_ID_ is a unique identifier associated with the virtual environment. Refer to the following example to see how to construct the .env file.

       ```bash
       # ==============================================================================
       # TicketWeb Auth System - Environment Bootstrap
       # ==============================================================================
       BUILD_ROOT="/home/waltonm@AD.QUEENSU.CA/web-project/build_root"
       BUILD_ID="Devel_MW"
       ```
  * Create the build root directory
    ```bash
    mkdir <path to your build root directory>
    ```
## Devel script installation

You can create links to the devel scripts in $HOME/.local/bin by running the following command

```bash
bash "$TICKETWEB_REPO_ROOT/devel/install-scripts"
```

## DB Creation

You should have a dedicated postgresql database available for ticketweb development purposes. It can be on the same system you are developing on, or entirely on some completely different system. On which ever system it is you can run a command like this:

```bash
sudo -u postgres createdb <db_name>

where _<db_name>_ should be some name like _ticketweb_devel_db_.

## Component installation

The following is a list of links to pages with instructions for installing each of the components:

 * Auth system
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