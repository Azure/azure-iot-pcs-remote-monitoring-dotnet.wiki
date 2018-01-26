# Running PCS Locally

## Contents
1. [Prerequisites](#prerequisites)
1. [Deploy azure services and set environment variables](#deploy-azure-services-and-set-environment-variables)
1. [Create self-signed certificate](#create-self-signed-certificate)
1. [Run the solution with docker-compose](#run-the-solution-with-docker-compose)
1. [Local Development Environment Setup](#local-development-environment-setup)

## Prerequisites
In order to run locally you will need to install these prerequisites.
If you are ready to customize a microservice, please see
[Local Development Environment Setup](#local-development-environment-setup)

1. Install [.git](https://git-for-windows.github.io/)

1. Clone the Remote Monioring Preconfigured Solution repo & submodules
[ [Java](https://github.com/Azure/azure-iot-pcs-remote-monitoring-java) | [.Net](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet) ]
    * *From your favorite command line or terminal:*
      ```
      git clone --recursive https://github.com/Azure/azure-iot-pcs-remote-monitoring-java
      ```
      ```
      git clone --recursive https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet
      ```
1. Make sure you have an  [Azure Subscription](https://azure.microsoft.com/free/)
([permissions guidelines](https://docs.microsoft.com/azure/iot-suite/iot-suite-permissions))

1. Install [Docker](https://www.docker.com/community-edition)

1. Install [Docker Compose](https://docs.docker.com/compose/install)

## Deploy azure services and set environment variables
1. Open a terminal/command-prompt window
1. Run `pcs login` to login to your azure account.
1. Run `pcs -s local` to create required azure resources and print out environment variables to console.
1. Copy the environment variables to `/scripts/local/.env` file.
Note: Environment variables set on local machine will always override the ones defined in .env file. Remove these environment variables from local machine if you are using .env file.

[To manually setup azure services and set environment variables, follow the steps [here](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/wiki/Manual-steps-to-create-azure-resources-for-local-setup).]

## Create self-signed certificate
1. Create subfolders `/app/certs` under `{path to remote monitoring repo}/azure-iot-pcs-remote-monitoring-{runtime}/scripts/local`
1. Generate self signed certificate and key by running the following command from `{path to remote monitoring repo}/azure-iot-pcs-remote-monitoring-{runtime}/scripts/local/app/certs`

`openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt`

## Run the solution with docker-compose
1. Navigate to `{path to remote monitoring repo}/azure-iot-pcs-remote-monitoring-{runtime}/scripts/local`
for Windows users or `{path to remote monitoring repo}\azure-iot-pcs-remote-monitoring-{runtime}\scripts\local`
for Mac/linux users.
1. Build and run solution with `docker-compose up`.
1. You should start to see log data (with no errors) for the running services. If you see errors,
please check your strings from [Set Environment Variables](#set-environment-variables).
1. Use `docker ps -a` to view running containers. If any of the containers have exited, you can use
`docker logs {container-id} --tail 1000` to view the last 1000 logs.

# Local Development Environment Setup
Ready to start modifying and customizing the services? You can use the following list to help set up
your developer environment. Once you have completed the setup, please see the README for each individual
microservice for further setup instructions on how to run locally. 


1. Install [Node.js](https://nodejs.org/en/download/)
1. Install [python based Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli) -- (`az`)
1. Install [node.js based Azure CLI](https://github.com/Azure/azure-xplat-cli) -- (`azure`)

*Also helpful: (optional)*
* Install [Postman](https://www.getpostman.com) for testing API requests 
* Install [VS Code](http://code.visualstudio.com/docs/?dv=osx)
* Create a [GitHub](https://github.com/) account for contributing and creating issues
* .git GUIs
  * [GitHub App](https://desktop.github.com)
  * Simple GUI (optional): [GitX](http://rowanj.github.io/gitx) (Mac only)
  * Advanced GUI (optional): [Tower](https://github.com/integrations/tower)
  * Advanced GUI (optional): [GitKraken](https://www.gitkraken.com)

## MacOS Setup

1. Install the [Prerequisites](#prerequisites)

*Java dev:*
* Install [IntelliJ IDEA Community](https://www.jetbrains.com/idea/download)
* Install [Gradle](https://gradle.org/install)
* Install [SBT](http://www.scala-sbt.org/download.html)

*.NET dev:*
* Install [IntelliJ Rider](https://www.jetbrains.com/rider) or 
* Install [Visual Studio for Mac](https://www.visualstudio.com/vs/visual-studio-mac/)
* Install [.NET Core 1.1.2](https://www.microsoft.com/net/download/core)

*Also helpful:*
* Install [VS Code](http://code.visualstudio.com/docs/?dv=osx)
* Install [python based Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli) (az)
* Install [node.js based Azure CLI](https://github.com/Azure/azure-xplat-cli)

*.git:*
* Install [.git CLI](https://git-scm.com/download/mac)

## Windows Setup

1. Install the [Prerequisites](#prerequisites)
1. Enable [Linux subsystem](https://msdn.microsoft.com/commandline/wsl/about) to run linux command line utilities

*.NET dev:*
* Install any edition of [Visual Studio 2017](https://www.visualstudio.com/downloads)
* Install [.NET Core Tools for Visual Studio 2017](https://www.microsoft.com/net/core#windowsvs2017)
* Install [.NET Core 1.x](https://www.microsoft.com/net/download/core)

*Java dev:*
* Install the latest [Java SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Install [IntelliJ IDEA Community](https://www.jetbrains.com/idea/download)
* Install the [Azure SDK for Java](https://docs.microsoft.com/java/azure/)
* Install [SBT](http://www.scala-sbt.org/download.html)

[azure-iot-hub]: https://azure.microsoft.com/services/iot-hub/
[azure-storage-account]: https://docs.microsoft.com/azure/storage/common/storage-create-storage-account#create-a-storage-account
[azure-document-db]: https://docs.microsoft.com/azure/cosmos-db/create-documentdb-dotnet
