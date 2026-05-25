The ticketweb is a system of interconnected components comprised by an authentication system and multiple applications.

## Design

An overview of the design of the entire system can be found [here](Ticketweb-System-Design).


## Installation

Unfortunately this software can only be developed and deployed on Linux now, and, although it wouldn't be absolutely impossible to use Windows for the purpose, the work involved would be too great, because the software now depends on Linux installation scripts and systemd unit files.

You can install any component in either development or production mode. If you are going to install any component in development mode, you must first set up the development environment.

## Setting up Ticketweb deployment environments

If you are installing any of the components for development purposes, you will want to set up a single unified development environment. Instructions on how do that are [here](Setting-up-the-development-environment).

When deploying in production mode, you may wish to have multiple environments. For instance, you might want a preview and a "true" production environment. Each component can, theoretically, be placed in a different environment, and the different environments can be on different systems. How to set up one such environment is described [here](Setting-up-a-production-environment).

## Component installation

The following is a list of links to pages with instructions for installing each of the components:

 * [Auth system](Auth-System-Deployment)
 * [Mock login portal](Mock-Login-Portal-Deployment) (for use with development)
 * Applications
      * [It Help](IT-Help-App-Deployment)
      * [Reporting](Reporting-App-Deployment)

## Building the deployment python wheels
Every so often, when developing, you will want to create a production release. To do this (assuming you have a development environment set up and made made changes to the code in your development repo), you can follow these steps:

1. Upgrade the _version_ fields in your python package specification files. The version numbers should always be made identical. The exact files that will need modifying are as follows:
    * $TICKETWEB_REPO_ROOT/applib/setup.cfg
    * $TICKETWEB_REPO_ROOT/authsystem/setup.cfg
    * $TICKETWEB_REPO_ROOT/apps/ithelp/setup.cfg
    * $TICKETWEB_REPO_ROOT/apps/reporting/setup.cfg
    * $TICKETWEB_REPO_ROOT/loginportal/setup.cfg
3. Create a target directory for new wheels to be dropped into.
   ```bash
   mkdir /tmp/new_wheels
   ```
4. Build all of the wheels
   ```bash
   mkdir ticketweb_build_all_wheels /tmp/new_wheels
   ```
5. In your broswer nagivate to the _releases_ page on github. The exact page is [https://github.com/quorit/ticketweb/releases](https://github.com/quorit/ticketweb/releases).
6. Click on the _Draft a new release_ button.
7. In the "Select tag" dropdown, choose _Create a new tag_.
8. Name the new tag v<new_version_number> where new_version_number is the one you used in all of your package specification files.
9. Select all of the newly built wheels for upload using the _Attach binaries from dropping them here or selecting them._ form control.
10. Click on _Publish release_

## Modifying application data

Sometimes, you may wish to change the page content. For instance in the _Data and Data support_ request form, you may wish to add another report source to the _Source of Report_ drop-down, or you may wish to modify the content of the _Please select an employee position_ widget in the _Onboarding data request_ form. Instructions on how to make this type of modification can be found [here](Modifying-Application-Data)

