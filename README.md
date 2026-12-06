# Azure VM Static Website Hosting using Terraform, Custom Script and SCP

## Project Overview
This project demonstrates how to host a static website on an Azure Linux Virtual Machine using Apache2.

Infrastructure is provisioned using Terraform, Apache is installed automatically using Azure Custom Script Extension, and website files are transferred from a local machine to the Azure VM using SCP over SSH.

## Architecture

![Architecture](architecture.png)


## Technologies Used

- Microsoft Azure
- Azure Virtual Machine (Ubuntu 22.04)
- Terraform
- Azure Custom Script Extension
- Apache2 Web Server
- Bash Scripting
- SSH and SCP
- HTML 

## Project Features

- Automated Azure infrastructure provisioning.
- Ubuntu VM deployment using Terraform.
- Automatic Apache installation using Custom Script Extension.
- Local-to-cloud HTML file transfer using SCP.
- Apache web directory configuration.
- Static website hosting using Azure Public IP.
- Automated website deployment using Bash.

## Deployment Workflow

1. Authenticate with Azure CLI.
2. Initialize Terraform.
3. Provision Azure networking and Linux VM.
4. Execute Apache installation through Custom Script Extension.
5. Transfer local index.html using SCP.
6. Copy website content into `/var/www/html/`.
7. Restart Apache.
8. Access the website through the Azure VM Public IP.

## Expected Result

A static website successfully hosted on an Azure Linux VM and accessible through its public IP address.

## Local-to-cloud HTML file transfer using SCP

```
scp -i Dwonloads/apache-web-vm_key.pem Downloads/index.html azureuser@172.198.168.237:home/azureuser
```
ssh your VM and check the file and copy the file in `/var/www/html/`.
```
- sudo cp index.html /var/www/html/
- sudo less /var/www/html/index.html
```

## Commands used for authentication 

- Log in to Azure
```
- az login
```

- Create Service Principal 
```
az ad sp create-for-rbac -n az-demo --role="Contributor" --scopes="/subscriptions/$SUBSCRIPTION_ID"
```
Note: Use the values generated here to export the variables in the next step

- Set env vars so that the service principal is used for authentication

```
export ARM_CLIENT_ID=""
export ARM_CLIENT_SECRET=""
export ARM_SUBSCRIPTION_ID=""
export ARM_TENANT_ID=""
```

## Cleanup

To avoid unnecessary Azure charges:

```bash
cd terraform
terraform destroy
```

## NOTE:- 
It is not safe to push a terraform.tfvars file to a public GitHub repository if it contains any sensitive information, passwords, API keys, tokens, or private configuration data.

---

<div align="center">

**If this project helped you, give the repo a ⭐. It helps more people find it.**

Built with ❤️ by **Saranjib Kuanar**

</div>
