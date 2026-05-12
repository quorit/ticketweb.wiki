## Elevate yourself to the root user

```bash
sudo -s
```
## Install pyenv

If you haven't done so already, install pyenv. Instructions on how to do so are [here](Installing-pyenv-for-production).

## Setting up the Python virtual environment

To set up the Python virtual environment follow these steps:
  * Choose a path for your python virtual environment. Normally this will be some subdirectory of _opt_
  * Make sure that the directory for the python virtual environment exists.
    ```bash
    mkdir <venv_root>
    ```
  * Create the python virtual environment using the Python version of your choice. (Version 3.14.3 is an acceptable choice for the time being).
  ```bash
  PYENV_ROOT=<pyenv_root>/versions/<python_version>/bin/python -m venv <venv_root>
  ```
  
  * Create the .env file in the root of your python virtual environment. This file should set the following two environment variables:
     1. BUILD_ROOT
     2. BUILD_ID

    _BUILD_ROOT_ refers to your build root directory. This directory is where configuration files are placed. In production mode it also has directories where built front end modules are placed. _BUILD_ID_ is a unique identifier associated with the virtual environment. Refer to the following example to see how to construct the .env file.

       ```bash
       # ==============================================================================
       # TicketWeb Auth System - Environment Bootstrap
       # ==============================================================================
       BUILD_ROOT="/opt/ticketweb/prod/build_root"
       BUILD_ID="Prod"
       ```
  * Create the build root directory
    ```bash
    mkdir <path to your build root directory>
    ```

## DB Creation

If you plan on installing the auth system component in the virtual environment, then you should have a dedicated postgresql database available. It can be on the same system you are developing on, or entirely on some completely different system. On which ever system it is, to create the db, you can run a command like this:

```bash
sudo -u postgres createdb <db_name>

where _<db_name>_ should be tied to the build id you have chosen for your Python virtual environment. In the future other components (besides the auth system) installed in the virtual environment may require the use of the same db too.

