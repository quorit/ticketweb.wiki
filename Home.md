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
| Reporting   | Development      |          |
|             | Production       |          |
| IT Help     | Development      |          |
|             | Production       |          |