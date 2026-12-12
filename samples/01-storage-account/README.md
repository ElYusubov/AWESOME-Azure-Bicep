# Lab 1: Deploy a storage account

Create your first Azure Storage account with Bicep. Complete the [first-deployment checklist](../../README.md#first-deployment-checklist) before starting.

## Learning objectives

- Read a Bicep resource declaration and parameter file.
- Deploy a resource group-scoped template.
- Review deployment outputs and Azure resources.

## Estimated time

About 10 minutes, excluding Azure provisioning time.

## Files

- `main.bicep` - storage account template
- `main.bicepparam` - parameter values and template reference
- `deploy-cli.sh` and `deploy.ps1` - optional deployment scripts

## Azure resources

The template creates one `Microsoft.Storage/storageAccounts` resource. It uses Standard_LRS replication and the Hot access tier. It does not create a blob container or upload data.

## Cost and subscription

Storage capacity and operations can incur charges. Check [Azure pricing](https://azure.microsoft.com/pricing/) for your region and subscription; free credits or allowances are not guaranteed to cover usage. Confirm that the intended subscription is selected before creating the resource group.

Use the dedicated group `rg-bicep-lab1` below. If that name already exists, choose another group name and replace it in every command. Do not deploy into or delete a group that contains resources you need to keep.

## Required permissions

You need permission to create and delete the resource group and deploy storage resources. Contributor at subscription scope typically provides these permissions. If an administrator creates the group for you, you need deployment permissions such as Contributor on that group, and the administrator must handle group creation and deletion.

## Prerequisites

- Azure CLI 2.53.0 or later and Bicep CLI 0.22.x or later, installed as described in the [first-deployment checklist](../../README.md#first-deployment-checklist).
- The repository cloned or downloaded, with a terminal open in this lab's folder.
- An Azure account signed in to the intended subscription.

## Deploy

Check the active subscription and make sure the dedicated group name is unused. `az group exists` should return `false`.

```text
az account show --output table
az group exists --name rg-bicep-lab1
```

Create the group, validate the template and parameters, then deploy:

```text
az group create --name rg-bicep-lab1 --location eastus
az deployment group validate --resource-group rg-bicep-lab1 --parameters main.bicepparam
az deployment group create --name lab1-storage --resource-group rg-bicep-lab1 --parameters main.bicepparam
```

The commands use Azure CLI and work in Bash or PowerShell. The parameter file's `using` statement points to `main.bicep`.

## Verify

Check the deployment state and outputs, then list the resources in the group:

```text
az deployment group show --name lab1-storage --resource-group rg-bicep-lab1 --query "{state:properties.provisioningState,outputs:properties.outputs}" --output json
az resource list --resource-group rg-bicep-lab1 --query "[].{name:name,type:type,location:location}" --output table
```

## Expected result

The deployment state is `Succeeded`. Its outputs include the storage account name and resource ID, and the resource list contains one storage account.

## Troubleshooting

- **`ResourceGroupNotFound`:** Check the selected subscription and group name, then create the dedicated group.
- **`AuthorizationFailed`:** Confirm the active subscription and ask an administrator to check your deployment permissions.
- **Storage account name is unavailable:** The default name is generated from the resource group, but storage account names are globally unique. Set an unused `storageAccountName` in `main.bicepparam` and retry validation.
- **Parameter file or template error:** Run `az --version` and `az bicep version`, confirm both meet the prerequisites, and check that `main.bicepparam` refers to `./main.bicep`.

## Clean up

First confirm the active subscription and inspect the dedicated group. Deleting a resource group is irreversible and deletes all resources and data in it.

```text
az account show --output table
az resource list --resource-group rg-bicep-lab1 --output table
az group delete --name rg-bicep-lab1
az group exists --name rg-bicep-lab1
```

Only delete the group if it is the dedicated lab group and contains nothing you need. Confirm the deletion when prompted. After it completes, `az group exists` should return `false`.

## Follow-up challenge

Set a custom storage account name in `main.bicepparam`, redeploy, and compare the deployment outputs.
