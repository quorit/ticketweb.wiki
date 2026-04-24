====== Ticketweb design, development, and deployment ======

The ticketweb is a system of interconnected components comprised by an authentication system and multiple applications.

===== Design =====

An overview of the design of the entire system can be found [[it:internal:ticketweb:overview|here]].

===== Ticketweb development environment =====

Unfortunately this software can only be developed and deployed on Linux now, and, although it wouldn't be absolutely impossible to use Windows for the purpose, the work involved would be too great, because the software now depends on Linux installation scripts and systemd unit files.

The development environment can be on a remote computer (desktop or server), or it can be on a local desktop PC that you are logged into. In any case you will want a single development environment to work with, so if you use different desktops at different times, you can either designate one of them as your development machine, or make use of a server. If developing remotely, you will need to have ssh access to the development machine. On the development machine it's a good idea to have root privileges too, because generally only the root user can configure postgresql and create new databases.



==== Development directory setup ====


To develop any of the ticketweb components it is recommended that all non-db components be developed within a single user directory. You can call name it anything you want and put it anywhere in your home directory. After you have created the directory follow these steps:

  * edit your //.bashrc// file to set the environment variable //TICKETWEB_DEVEL// as the path of your new directory. For example the following lines could be added.<code>
TICKETWEB_DEVEL="$HOME/ticketweb-devel"
export TICKETWEB_DEVEL</code>We don't actually need to do this. It's really only for the purpose of keeping these instructions simple.
  * After you have done this, in all of the open terminals that you plan on doing RT doing development work in, reload //.bashrc// with the following command<code>
source ~/.bashrc</code>  
  * Create the //"$TICKETWEB_DEVEL"/git-repos// subdirectory<code>
mkdir --parents "$TICKETWEB_DEVEL"/git-repos</code>
  * Create the //"$TICKETWEB_DEVEL"/python-venv// subdirectory and make it a python virtual environment.<code>
python -m venv "$TICKETWEB_DEVEL"/python-venv</code>

===== Authsystem deployment =====

Instructions on how to deploy the authsystem for development in the //"$TICKETWEB_DEVEL"/python-venv// virtual environment can be found [[it:internal:ticketweb:auth_system:development|here]].

Instructions on how to deploy the authsystem for production (in any python virtual environment) can be found [[it:internal:ticketweb:auth_system:production|here]].

==== Applications ====

^ Application server id ^ Summary ^
| [[it:internal:ticketweb:applications:reporting:start|reporting]]  | Web forms for the UAR/OUR reporting team | 


