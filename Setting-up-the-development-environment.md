The development environment can be on a remote computer (desktop or server), or it can be on a local desktop PC that you are logged into. In any case you will want a single development environment to work with, so if you use different desktops at different times, you can either designate one of them as your development machine, or make use of a server. If developing remotely, you will need to have ssh access to the development machine. On the development machine it's a good idea to have root privileges too, because generally only the root user can configure Postgresql and create new databases.

## Installing NVM and node.
You must install NVM (Node Version Manager) locally. Instructions for how to do that are [here](https://github.com/nvm-sh/nvm#installing-and-updating).

You must also install node locally. *It is not a good idea to install node as root*, because node packages could potentially have trojan horses inside of them. For instructions on how to install node locally, set [here](https://github.com/nvm-sh/nvm#installing-and-updating).


## Creating the development directories.

Three directores are needed for development of ticketweb components:
  1. The GitHub ticketweb repo dir
  2. The python virtual environment directory
  3. The build root.

Decide what these directories are going to be make sure that they exist.

## Setting up the environment variables

Two environment variables should be set as follows:

| Directory | Environment variables
| -- | -- |
| Python virtual environment dir | TICKETWEB_DEVEL_VENV_ ROOT |
| Ticketweb repo dir | TICKETWEB_REPO_ROOT |

You will probably want to set them in your $HOME/.bashrc file. Make sure that the environment variables are set before continuing. You can start a new terminal to do that.


## Setting up the repo dir

To set up the repo dir follow these steps:

  * Make sure that the repo dir exists.
    ```
    mkdir -p "$TICKETWEB_REPO_ROOT"
    ```
  * Clone the ticketweb repo into the directory.
    ```
    git clone git@github.com:quorit/ticketweb.git
    ```

## Setting up the Python virtual environment

To set up the Python virtual environment follow these steps:
  * Make sure that the directory for the python virtual environment exists.
    ```bash
    mkdir "$TICKETWEB_DEVEL_VENV_ROOT"
    ```
  * Decide if you want to use _pyenv_ with your virtual environment. You can use _pyenv_ to fix the version of python inside your virtual environment. If you do this, your you will insulate your development environment against certain system upgrades (i.e. system upgrades that upgrade the system version of python). However it may be to your benefit not to do this, because the system version of Python will always be very up to date, and by *not* using _pyenv_ you will force you to always work with an up to date version of python when developing. How to set up and use _pyenv_ is outside the scope of this document. Note that when the system version of Python is upgraded, all virtual environments not employing _pyenv_ have to be recreated.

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
