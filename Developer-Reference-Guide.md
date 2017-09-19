# Reference Guide
This article provides a list of frequently used tasks in the day-to-day development process in the Remote monitoring solution. 
* [Deploy a PCS from the command line](#deploy-a-pcs-from-the-command-line)
* [SSH into a VM](#ssh-into-a-vm)
* [Replace a running container with the latest images from PCS Dockerhub](#replace-a-running-container-with-the-latest-images-from-pcs-dockerhub)
* [Running the PCS Web UI against deployed services](running-the-pcs-web-ui-against-deployed-services)
* [Updating deployed containers](#updating-deployed-containers)
* [Deploying containers from custom docker-hub account](#deploying-containers-from-custom-docker-hub-account)
* [Changing container names](changing-container-names)
* [Running all PCS microservices locally](#running-all-pcs-microservices-locally)

## Deploy a PCS from the command line
1. Clone the pcs-cli repo
   ```
   git clone https://github.com/Azure/pcs-cli.git
   ```
1. Follow the instructions in the README.md for [How to use the CLI](https://github.com/Azure/pcs-cli#how-to-use-the-cli)

## SSH into a VM
**Prerequisites**
* To SSH into a VM, need to know your VM sign in information from deployment
* Find your VM's SSH address from the Azure Portal.
    * Navigate to the VM in the Azure Portal (portal.azure.com > Resource Groups > Select Resource Group for your PCS > Select Virtual Machine)
    * You can also select "Connect" from your VM's portal page which will display your ssh command. 

**Sign into a VM**
* To sign into a VM using bash, use your username followed by the IP address of the VM and enter your sign in credentials.
  ```
  ssh myusername@12.34.567.890
  ```

## Start simulations from VM
1. Sign into the vm with the instructions above
1. navigate to the app folder from the home directory: `cd /app`
1. run the simulation script from the terminal
   ```
   ./simulate.sh
   ```

   This will create the default simulations with the following command
   ```
   POST https://localhost/devicesimulation/v1/simulations?template=default
   ```

## Replace a running container with the latest images from PCS Dockerhub
* These instructions are for pulling the latest from the default pcs dockerhub images from https://hub.docker.com/r/azureiotpcs/, to add your own images, please see [Deploying containers from custom docker-hub account](#deploying-containers-from-custom-docker-hub-account)

### Basic
1. SSH into your deployment's VM using the instructions above
1. navigate to the app folder from the home directory: `cd /app`

#### To update all containers
1. run the update.sh script from the command line
   ```
   ./update.sh
   ```
      This will update and redeploy every service based on the latest images in [Dockerhub](https://hub.docker.com/r/azureiotpcs/).


#### To update all containers and environment variables
1. run the start.sh script from the command line
   ```
   ./start.sh
   ```

   This will reset all of the environment variables needed for your containers and redeploy the services based on the latest images in dockerhub.

### Standard
#### Prerequisites
1. Clone [pcs-cli repo](https://github.com/Azure/pcs-cli)
1. [Install az](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
1. [Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
1. Access to the Subscription with your deployment

#### One-time setup to create a container service for Kubernetes
1. `az login`
1. `az account set --subscriptions {your-azure-subscription-id}`
1. `az acs create -n {myClusterName} -d {myDNSPrefix} -g {resouceGroup} -t kubernetes --generate-ssh-keys`
1. `az acs kubernetes get-credentials -g {myResorceGroupName} -n {myClusterName} --ssh-key-file ~\.ssh\{path-to-ssh-key}`

#### To deploy Docker images through Kubernetes
Verify that you have access with `kubectl get nodes`

1. `kubectl create -f .\remotemonitoring\scripts\nginx-ingress-controller.yaml`
1. Go to your resource group on [portal.azure.com](http://portal.azure.com)
    and set up friendly DNS name for Public IP address that got created in 
   (One-time setup to create a container service for Kubernetes)[#one-time-setup-to-create-a-container-service-for-kubernetes]. 
   It will start with **{myClusterName}**. To confirm, match the IP address with
   "LoadBalancer Ingress" by running `kubectl describe svc nginx-ingress`
1. Add actual values in the ConfigMap section in file
   [all-in-one.yaml](https://github.com/Azure/pcs-cli/blob/master/remotemonitoring/scripts/all-in-one.yaml)
   and
   [deployment-configmap.yaml](https://github.com/Azure/pcs-cli/blob/master/remotemonitoring/scripts/individual/deployment-configmap.yaml).
   Values to replace will be of format **"{...}"**. Some examples below.
    * **{DNS}** with value from step 2
    * **{IoT Hub connection string}**
    * **{DocumentDB connection string}**
1. `kubectl create -f .\remotemonitoring\scripts\all-in-one.yaml`

> **Important** \
\
If your account doesn't have the Azure Active Directory (AAD) and subscription
permissions to create a service principal, then the command generates an error
similar to **Insufficient privileges to complete the operation**. \
Also, when using **--generate-ssh-keys**, if one key already exists at
`~/.ssh/id_rsa` then it will be used.

#### View the Kubernetes Dashboard for Standard Deployments
To view Kubernetes dashboard, run the following command, which will start a local
web proxy for your cluster (it will start a local server at http://127.0.0.1:8001/ui):

`az acs kubernetes browse -g {myResourceGroupName} -n {myClusterName} --ssh-key-file {path to ssh file}`

## Running the PCS Web UI against deployed services
TODO

## Updating deployed containers
TODO

## Deploying containers from custom docker-hub account
How to edit the build and deployment scripts in {repo}/scripts/docker to upload the containers to a docker-hub account
TODO

## Changing container names
How to edit the build and deployment scripts in {repo}/scripts/docker to change the container names 
TODO

## Running all PCS microservices locally
TODO
[custom-docker-hub](Deploy-containers-from-custom-docker-hub-account)
