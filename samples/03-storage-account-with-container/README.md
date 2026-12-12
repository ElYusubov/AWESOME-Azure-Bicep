# Lab 3: Create a storage account and blob container

Create a private blob container inside a storage account with one Bicep deployment.

## Learning objectives

- Declare child resources with the `parent` property.
- Understand how a parent-child relationship creates a deployment dependency.
- Review outputs from a template that creates multiple resources.

## Estimated time

About 10 minutes, excluding Azure provisioning time.

## Files

- `main.bicep` - storage account, blob service, and container template
- `main.bicepparam` - container parameter and template reference
- `deploy-cli.sh` and `deploy.ps1` - optional deployment scripts

## Azure resources

The template creates a Standard_LRS storage account, its default blob service, and a private blob container. Public access to the container is disabled.

## Cost and subscription

Storage capacity, transactions, and data retrieval can incur charges. Check [Azure pricing](https://azure.microsoft.com/pricing/) for your region and subscription; free credits or allowances are not guaranteed to cover usage. Confirm that the intended subscription is selected before creating the resource group.

Use the dedicated group `rg-bicep-lab3` below. If that name already exists, choose another group name and replace it in every command. Do not deploy into or delete a group that contains resources you need to keep.

## Required permissions

You need permission to create and delete the resource group and deploy storage resources. Contributor at subscription scope typically provides these permissions. If an administrator creates the group for you, you need deployment permissions such as Contributor on that group, and the administrator must handle group creation and deletion.

## Prerequisites

- Complete [Lab 1](../01-storage-account/README.md), [Lab 2](../02-storage-account-tags/README.md), and the [first-deployment checklist](../../README.md#first-deployment-checklist).
- Azure CLI 2.53.0 or later and Bicep CLI 0.22.x or later.
- The repository cloned or downloaded, with a terminal open in this lab's folder.
- An Azure account signed in to the intended subscription.

## Deploy

Check the active subscription and make sure the dedicated group name is unused. `az group exists` should return `false`.

```text
az account show --output table
az group exists --name rg-bicep-lab3
```

Create the group, validate the template and parameters, then deploy:

```text
az group create --name rg-bicep-lab3 --location eastus
az deployment group validate --resource-group rg-bicep-lab3 --parameters main.bicepparam
az deployment group create --name lab3-container --resource-group rg-bicep-lab3 --parameters main.bicepparam
```

The commands use Azure CLI and work in Bash or PowerShell. The parameter file's `using` statement points to `main.bicep`.

## Verify

Check the deployment state and outputs, then list the resources in the group:

```text
az deployment group show --name lab3-container --resource-group rg-bicep-lab3 --query "{state:properties.provisioningState,outputs:properties.outputs}" --output json
az resource list --resource-group rg-bicep-lab3 --query "[].{name:name,type:type}" --output table
```

## Expected result

The deployment state is `Succeeded`. Its outputs include the storage account name, resource ID, and container name. The resource list contains the storage account and its blob service and container child resources.

## Troubleshooting

- **`ResourceGroupNotFound`:** Check the selected subscription and group name, then create the dedicated group.
- **`AuthorizationFailed`:** Confirm the active subscription and ask an administrator to check your deployment permissions.
- **Container name is rejected:** Container names must be 3-63 characters and use lowercase letters, numbers, or hyphens. Update `containerName` in `main.bicepparam`.
- **Parameter file or template error:** Run `az --version` and `az bicep version`, confirm both meet the prerequisites, and check that `main.bicepparam` refers to `./main.bicep`.

## Clean up

First confirm the active subscription and inspect the dedicated group. Deleting a resource group is irreversible and deletes all resources and data in it.

```text
az account show --output table
az resource list --resource-group rg-bicep-lab3 --output table
az group delete --name rg-bicep-lab3
az group exists --name rg-bicep-lab3
```

Only delete the group if it is the dedicated lab group and contains nothing you need. Confirm the deletion when prompted. After it completes, `az group exists` should return `false`.

## Follow-up challenge

Change `containerName` in `main.bicepparam`, redeploy, and verify that the deployment outputs show the new name.
