Use this troubleshooting guide to help to identify and resolve commonly encountered issues for Azure IoT Preconfigured Solutions development tasks.

If you are unable to find the solution to an issue here, please check out our [Developer Reference Guide](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/wiki/Developer-Reference-Guide) or file an [issue](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/issues).

# Contents
* [What to do when a deployment fails](#what-to-do-when-a-deployment-fails)
* [View aggregated logs for deployed services](#view-aggregated-logs-for-deployed-services)
* [View logs for a deployed service](#view-logs-for-a-deployed-service)
* [Troubleshooting common errors](#troubleshooting-common-errors)

## What to do when a deployment fails
When starting a new deployment from the pcs-cli, you may see output showing one of the deployed resources fails. More information is available from portal.azure.com under Resource Groups > Your Resource Group > Deployments > Your Deployment > Operation Details.

Check that you don't need to update some setting with your subscription (like too many IoT Hubs), delete the resource group with the failure, and try again.

We are working on a solution to redeploy a single failed resource, stay tuned.

## View logs for deployed services
1. Sign into the vm with the instructions above
1. navigate to the app folder from the home directory: `cd /app`
1. run the logs script from the terminal (root access required)
   ```
   sudo ./logs.sh
   ```
## View logs for a deployed service
TODO

## Troubleshooting common errors
### How do I know if the app is running?
TODO
### How do I know if telemetry is flowing?
TODO
### How do I upgrade my map key so I see devices on a dynamic map?
TODO
### How do I switch to a static map?
TODO
