# How To...
* [Deploy a PCS from the command line](#deploy-a-pcs-from-the-command-line)
* [SSH into a VM](#ssh-into-a-vm)

## Deploy a PCS from the command line
TODO

## SSH into a VM
**Prerequisite**
- To SSH into a VM, need to know your VM sign in information from deployment

- To sign into a VM, use your username followed by the IP address of the VM and enter your sign in credentials.
  ex: `ssh myusername@12.34.567.890`
- To find your VM's IP address:
    - Navigate to the VM in the Azure Portal (portal.azure.com > Resource Groups > Select Resource Group for your PCS > Select Virtual Machine)
    - You can also select "Connect" from your VM's portal page which will display your ssh command. 

## Replace a running container
### Basic
- SSH into your deployment's VM (ex: myusername@12.34.567.890)

### Standard
TODO

## Running the PCS Web UI against deployed services
TODO

## Updating a deployed container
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
