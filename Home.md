The ticketweb is a system of interconnected components comprised by an authentication system and multiple applications.

## Design

An overview of the design of the entire system can be found [here](Ticketweb-System-Design).

## Ticketweb development environment

Unfortunately this software can only be developed and deployed on Linux now, and, although it wouldn't be absolutely impossible to use Windows for the purpose, the work involved would be too great, because the software now depends on Linux installation scripts and systemd unit files.

The development environment can be on a remote computer (desktop or server), or it can be on a local desktop PC that you are logged into. In any case you will want a single development environment to work with, so if you use different desktops at different times, you can either designate one of them as your development machine, or make use of a server. If developing remotely, you will need to have ssh access to the development machine. On the development machine it's a good idea to have root privileges too, because generally only the root user can configure postgresql and create new databases.

### Development directory setup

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
## Auth system deployment

To develop any of the ticketweb components it is recommended that all non-db components be developed within a single user directory. You can call name it anything you want and put it anywhere in your home directory. After you have created the directory follow these steps:

* Edit your `.bashrc` file to set the environment variable `TICKETWEB_DEVEL` as the path of your new directory. For example the following lines could be added:

    ```bash
    TICKETWEB_DEVEL="$HOME/ticketweb-devel"
    export TICKETWEB_DEVEL
    ```
    We don't actually need to do this. It's really only for the purpose of keeping these instructions simple.
* After you have done this, in all of the open terminals that you plan on doing RT doing development work in, reload `.bashrc` with the following command:
    ```bash
    source ~/.bashrc
    ```
* Create the `"$TICKETWEB_DEVEL"/git-repos` subdirectory:
    ```bash
    mkdir --parents "$TICKETWEB_DEVEL"/git-repos
    ```
* Create the `"$TICKETWEB_DEVEL"/python-venv` subdirectory and make it a python virtual environment:
    ```bash
    python -m venv "$TICKETWEB_DEVEL"/python-venv
    ```
## Devel script installation

You can create links to the devel scripts in $HOME/.local/bin by running the following command

```bash
bash "$TICKETWEB_REPO_ROOT/devel/install-scripts"
```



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

### Edit the following configuration files.
1. 
2.
 






* Install the auth system from the 

Instructions on how to deploy the authsystem for development in the `"$TICKETWEB_DEVEL"/python-venv` virtual environment can be found [here](it:internal:ticketweb:auth_system:development).

Instructions on how to deploy the authsystem for production (in any python virtual environment) can be found [here](it:internal:ticketweb:auth_system:production).

### Applications

| Application server id | Summary |
| :--- | :--- |
| [reporting](it:internal:ticketweb:applications:reporting:start) | Web forms for the UAR/OUR reporting team |