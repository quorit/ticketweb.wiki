

## Elevate yourself to the root user

```bash
sudo -s
```
## Install pyenv

You have to install pyenv if it is not already installed. Instructions on how to do so are [here](Installing-pyenv-for-production) 

To install pyenv, follow these steps:

  * Choose an appropriate directory and make sure that exists, such as _opt/pyenv_

    ```bash
    mkdir -p <penv_root>
    ```
  * Copy over the files from git
    ```bash
    git clone https://github.com/pyenv/pyenv.git <penv_root>
    ```
  * Choose a version of Python that you want to work with and install it. For the time being 3.14.3 will work.

    ```bash
    PYENV_ROOT=<penv_rooot> <penv_root>/bin/pyenv install 3.14.3
    ```
## Create a Python virtual environment

To create the Python virtual envi


 Ensure that the needed libraries are installed, if they aren't already

```bash
sudo dnf install git gcc make zlib-devel bzip2-devel readline-devel sqlite-devel openssl-devel tk-devel libffi-devel xz-devel libuuid-devel gdbm-devel libnsl2-devel
```




## Setting up the Python virtual environment




To set up the Python virtual environment follow these steps:
  * Choose a path for your python virtual environment. Normally this will be some subdirectory of _opt_
  * Make sure that the directory for the python virtual environment exists.
    ```bash
    mkdir <venv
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

where _<db_name>_ should be tied to the build id you have chosen for your Python virtual environment.