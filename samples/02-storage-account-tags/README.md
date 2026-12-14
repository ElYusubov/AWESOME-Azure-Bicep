# Lab 2: Add tags to a storage account

Build on Lab 1 by adding environment-based tags to a storage account.

## Learning objectives

- Use a Bicep variable to define a set of tags.
- Pass an environment value through a parameter file.
- Inspect tags on a deployed Azure resource.

## Estimated time

About 10 minutes, excluding Azure provisioning time.

## Files

- `main.bicep` - storage account template and tag definitions
- `main.bicepparam` - environment parameter and template reference
- `deploy-cli.sh` and `deploy.ps1` - optional deployment scripts

## Azure resources

The template creates one `Microsoft.Storage/storageAccounts` resource with Standard_LRS replication and the Hot access tier. The account receives `environment`, `workload`, and `managedBy` tags. The default environment is `dev`.

## Cost and subscription

Storage capacity and operations can incur charges. Check [Azure pricing](https://azure.microsoft.com/en-us/pricing/) for your region and subscription; free credits or allowances are not guaranteed to cover usage. Confirm that the intended subscription is selected before creating the resource group.

Use the dedicated group `rg-bicep-lab2` below. If that name already exists, choose another group name and replace it in every command. Do not deploy into or delete a group that contains resources you need to keep.

## Required permissions

You need permission to create and delete the resource group and deploy storage resources. Contributor at subscription scope typically provides these permissions. If an administrator creates the group for you, you need deployment permissions such as Contributor on that group, and the administrator must handle group creation and deletion.

## Prerequisites

- Complete [Lab 1](../01-storage-account/README.md) and the [first-deployment checklist](../../README.md#first-deployment-checklist).
- Azure CLI 2.53.0 or later and Bicep CLI 0.22.x or later.
- The repository cloned or downloaded, with a terminal open in this lab's folder.
- An Azure account signed in to the intended subscription.

## Deploy

Check the active subscription and make sure the dedicated group name is unused. `az group exists` should return `false`.

```text
az account show --output table
az group exists --name rg-bicep-lab2
```

Create the group, validate the template and parameters, then deploy:

```text
az group create --name rg-bicep-lab2 --location eastus
az deployment group validate --resource-group rg-bicep-lab2 --parameters main.bicepparam
az deployment group create --name lab2-tags --resource-group rg-bicep-lab2 --parameters main.bicepparam
```

The commands use Azure CLI and work in Bash or PowerShell. The parameter file's `using` statement points to `main.bicep`.

## Verify

Check the deployment state and outputs, then inspect the storage account and its tags:

```text
az deployment group show --name lab2-tags --resource-group rg-bicep-lab2 --query "{state:properties.provisioningState,outputs:properties.outputs}" --output json
az storage account list --resource-group rg-bicep-lab2 --query "[].{name:name,tags:tags}" --output json
```

## Expected result

The deployment state is `Succeeded`. The outputs include the storage account name, resource ID, and `dev` environment. The account has the `environment`, `workload`, and `managedBy` tags.

## Troubleshooting

- **`ResourceGroupNotFound`:** Check the selected subscription and group name, then create the dedicated group.
- **`AuthorizationFailed`:** Confirm the active subscription and ask an administrator to check your deployment permissions.
- **The environment value is rejected:** `main.bicep` allows only `dev`, `test`, or `prod`. Set one of these values in `main.bicepparam`.
- **Parameter file or template error:** Run `az --version` and `az bicep version`, confirm both meet the prerequisites, and check that `main.bicepparam` refers to `./main.bicep`.

## Clean up

First confirm the active subscription and inspect the dedicated group. Deleting a resource group is irreversible and deletes all resources and data in it.

```text
az account show --output table
az resource list --resource-group rg-bicep-lab2 --output table
az group delete --name rg-bicep-lab2
az group exists --name rg-bicep-lab2
```

Only delete the group if it is the dedicated lab group and contains nothing you need. Confirm the deletion when prompted. After it completes, `az group exists` should return `false`.

## Follow-up challenge

Change the `environment` value to `test` or `prod`, redeploy, and confirm the tag and output reflect the new value.
