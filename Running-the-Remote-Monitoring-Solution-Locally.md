# Running PCS Locally

## Contents
1. [Prerequisites](#prerequisites)
1. [Deploy Required Azure Services](#deploy-required-azure-services)
1. [Set Environment Variables](#set-environment-variables)
   * [Where to find required values for deployed Azure resources](#where-to-find-required-values-for-deployed-azure-resources)
        * [Locate your DocumentDb Connection string](#locate-your-documentdb-connection-string)
        * [Locate your Storage Account strings](#locate-your-storage-account-strings)
        * [Locate your IoT Hub strings](#locate-your-iot-hub-strings)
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

## Deploy Required Azure Services
As you will be hosting the solution on your local machine, you can host most of the services locally and will not
need all of the default deployed services like VMs. However, in order for your local setup to work there are a
few services you will need:
* [Azure IoT Hub][azure-iot-hub]
* [Azure Storage Account][azure-storage-account]
* [Azure Document Db][azure-document-db]

1. Sign in at https://portal.azure.com 
1. Create a new [Azure IoT Hub][azure-iot-hub]
    ![image](https://user-images.githubusercontent.com/3317135/32386528-ce19ba6c-c07e-11e7-8cf5-f3a321567e29.png)
    ![image](https://user-images.githubusercontent.com/3317135/32386597-025462b4-c07f-11e7-9077-6b61fbee0a80.png)
1. Create an [Azure Storage Account][azure-storage-account]
    ![image](https://user-images.githubusercontent.com/3317135/32387129-b34bd042-c080-11e7-9207-eb31affba13d.png)
    ![image](https://user-images.githubusercontent.com/3317135/32387060-85c42444-c080-11e7-98dc-8b6dd75a5ab9.png)
1. Create an [Azure Document Db][azure-document-db].
    
    a. ![image](https://user-images.githubusercontent.com/3317135/32387289-3545d9b2-c081-11e7-813c-05c186de0d88.png)

    b. ![image](https://user-images.githubusercontent.com/3317135/32387334-691a3508-c081-11e7-88ea-93b50ad6df8b.png)

    c. Be sure to also set the consistency level to *`strong`* under *Your Document Db* >
   **Default consistency** > `strong`> *save*.

## Set Environment Variables
The configuration files for each microservice reference some environment variables that need to be created at
least once. These environment variables are used to specify connection information for your Azure resources,
among other things. Local setup requires the following environment variables to be set:

* `PCS_TELEMETRY_DOCUMENTDB_CONNSTRING`
* `PCS_STORAGEADAPTER_DOCUMENTDB_CONNSTRING`
* `PCS_TELEMETRYAGENT_DOCUMENTDB_CONNSTRING`
* `PCS_IOTHUBREACT_AZUREBLOB_ACCOUNT`
* `PCS_IOTHUBREACT_AZUREBLOB_KEY`
* `PCS_IOTHUBREACT_AZUREBLOB_ENDPOINT_SUFFIX`
* `PCS_IOTHUB_CONNSTRING`
* `PCS_IOTHUBREACT_ACCESS_CONNSTRING`
* `PCS_IOTHUBREACT_HUB_NAME`
* `PCS_IOTHUBREACT_HUB_ENDPOINT`
* `PCS_IOTHUBREACT_HUB_PARTITIONS`

1. Open the `.env` file under azure-iot-pcs-remote-monitoring-{runtime} > scripts > docker > local

Note: Environment variables set on local machine will always override the ones defined in `.env` file. Remove these environment variables from local machine if you are using `.env` file.
> `.env`. This is the default environment variables file for [docker-compose](https://docs.docker.com/compose/env-file/).
Notice that the required environment variables are listed in this file.
1. Locate the required strings in the Azure portal. You can refer to the instructions below to
learn [Where to find required values for deployed Azure resources](#where-to find-required-values-for-deployed-azure-resources)
1. Copy these values to the correct environment variable in the .env file. For example:
    ```
    PCS_IOTHUBREACT_HUB_PARTITIONS=4
    ```
1. When you are finished you can refer to the instructions below to
[Run the solution with docker-compose](#run-the-solution-with-docker-compose)

### Where to find required values for deployed Azure resources
#### 1. Locate your DocumentDb Connection string

1. From the [Azure portal](https://portal.azure.com) navigate to the
[DocumentDb][azure-document-db] created in [Deploy Required Azure Services](#deploy-required-azure-services)

1.  Locate the value for your DocumentDb connection string under *Your Document Db* >
   **Keys** > **Primary Connection String** 

    ![image](https://user-images.githubusercontent.com/3317135/32390521-f8dcd8c6-c08b-11e7-8cf1-a58f9590589d.png)

#### 2. Locate your Storage Account strings
For more information visit
[Manage your storage access keys](https://docs.microsoft.com/azure/storage/common/storage-create-storage-account#manage-your-storage-account).

1. From the [Azure portal](https://portal.azure.com) navigate to the
[Storage Account][azure-storage-account] created in [Deploy Required Azure Services](#deploy-required-azure-services)

1. Locate the value for your Azure blob account and key under *Your storage account* > **Access keys**

    ![image](https://user-images.githubusercontent.com/3317135/32397819-f3488906-c0a8-11e7-88b8-1b9cc85f1405.png)

1. Locate the value for your [endpoint suffix](https://docs.microsoft.com/azure/storage/common/storage-create-storage-account#storage-account-endpoints)
under *Your storage account* > **Properties** > **Primary Blob Service Endpoint** >
take the value in the URI after the "blob." (eg. `core.windows.net`)

    ![image](https://user-images.githubusercontent.com/3317135/32397468-3279cd76-c0a7-11e7-94d1-e6f3d4e4c237.png) 

#### 3. Locate your IoT Hub strings
For official documentation on IotHub strings please see [Understand Different Connection Strings in Azure IoT Hub](https://blogs.msdn.microsoft.com/iotdev/2017/05/09/understand-different-connection-strings-in-azure-iot-hub/).

1. From the [Azure portal](https://portal.azure.com) navigate to the
[IoT Hub][azure-iot-hub] created in [Deploy Required Azure Services](#deploy-required-azure-services).

1. Locate the value for `PCS_IOTHUB_CONNSTRING` and `PCS_IOTHUBREACT_ACCESS_CONNSTRING` under *Your IoT Hub* >
   **Shared access policies** > **Connection string -- primary key**.

    ![image](https://user-images.githubusercontent.com/3317135/32389836-444eca06-c089-11e7-954f-5b5020926763.png)

1. Locate the values for your hub name, endpoint, and partitions under *Your IoT Hub* > **Endpoints** > **events**.

    ![image](https://user-images.githubusercontent.com/3317135/32390136-7667c53c-c08a-11e7-9717-947670ec696b.png)

## Create self-signed certificate
1. Create subfolders `/app/certs` under `{path to remote monitoring repo}/azure-iot-pcs-remote-monitoring-{runtime}/scripts/local`
1. Generate self signed certificate and key by running the following command from `{path to remote monitoring repo}/azure-iot-pcs-remote-monitoring-{runtime}/scripts/local/app/certs`

`openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt`

## Run the solution with docker-compose
1. Open a terminal/command-prompt window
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
