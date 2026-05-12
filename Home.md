The ticketweb is a system of interconnected components comprised by an authentication system and multiple applications.

## Design

An overview of the design of the entire system can be found [here](Ticketweb-System-Design).


## Installation

Unfortunately this software can only be developed and deployed on Linux now, and, although it wouldn't be absolutely impossible to use Windows for the purpose, the work involved would be too great, because the software now depends on Linux installation scripts and systemd unit files.

You can install any component in either development or production mode. If you are going to install any component in development mode, you must first set up the development environment.

### Setting up Ticketweb deployment environments

If you are installing any of the components for development purposes, you will want to set up a single unified development environment. Instructions on how do that are [here](Setting-up-the-development-environment).

When deploying in production mode, you may wish to have multiple environments. For instance, you might want a preview and a "true" production environment. Each component can, theoretically, be placed in a different environment, and the different environments can be on different systems. How to set up one such environment is described [here](Setting-up-a-production-environment).

## Component installation

The following is a list of links to pages with instructions for installing each of the components:

 * [Auth system](Auth-System-Deployment)
 * [Mock login portal](Mock-Login-Portal-Deployment) (for use with development)
 * Applications
      * [It Help](IT-Help-App-Deployment)
      * [Reporting](Reporting-App-Deployment)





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