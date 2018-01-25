1. [Deploy Required Azure Services](#deploy-required-azure-services)
1. [Set Environment Variables](#set-environment-variables)
   * [Where to find required values for deployed Azure resources](#where-to-find-required-values-for-deployed-azure-resources)
        * [Locate your DocumentDb Connection string](#locate-your-documentdb-connection-string)
        * [Locate your Storage Account strings](#locate-your-storage-account-strings)
        * [Locate your IoT Hub strings](#locate-your-iot-hub-strings)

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
