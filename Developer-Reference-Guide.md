# Reference Guide
This article provides a list of frequently used tasks in the day-to-day development process in the Remote monitoring solution. 
* [Deploy a PCS from the command line](#deploy-a-pcs-from-the-command-line)
* [SSH into a VM](#ssh-into-a-vm)
* [Replace a running container](#replace-a-running-container)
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

## Replace a running container
* These instructions are for pulling the latest from the default pcs dockerhub images, to add your own images, please see [Deploying containers from custom docker-hub account](#deploying-containers-from-custom-docker-hub-account)

### Basic
1. SSH into your deployment's VM using the instructions above
1. navigate to the app folder from the home directory: `cd /app`
1. run the start.sh script from the terminal
   ```
   ./start.sh
   ```

   This will reset all of the environment variables needed for your containers and redeploy the services based on the latest images in dockerhub. 

### Standard
TODO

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
