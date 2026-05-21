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

## Modifying application data

The content of the applications is partly based on JSON data shared between the front ends and the back ends.

The following table shows you where the data is located.

| Application | Deployment mode  | Location |
| --          | ---              | ---      |
| IT Help     | Development      | $TICKETWEB_REPO_ROOT/apps/ithelp/src/ticketweb_apps_ithelp/shared-data/init_data.json |         |
|             | Production       | /var/lib/ticketweb/<build_id>/apps/ithelp/init_data.json         |
| Reporting   | Development      | $TICKETWEB_REPO_ROOT/apps/ithelp/src/ticketweb_apps_reporting/shared-data/init_data.json |           |
|             | Production       | /var/lib/ticketweb/<build_id>/apps/reporting/init_data.json         |

In the above table, the meaning of _$TICKETWEB_REPO_ROOT_ is described [here](Setting-up-the-development-environment), and the meaning of <build_id> is described [here](Setting-up-a-production-environment).

If the deployment mode is "Development" you will be changing actual source code in local repository. If the deployment mode is "Production" you will only be changing installed data. When deploying in production mode, upon reinstall (possibly because of an update), if the source data files don't match the existing data files, no overwrite will occur. Instead the new file will still be installed, but the suffix _.new_ will be appended to it. This is so you don't accidentally undo changes that you made to production data.

After modifying the data, you don't have to do any server restarts (either in development or production), because the server re-loads this data on every http request. Furthermore, you don't have to rebuild the front end, since the web-browser re-loads the data on every page fetch. However, because of how browsers cache data behind the scenes, a user may have to wait a minute or two before page reloading will actually have an effect.