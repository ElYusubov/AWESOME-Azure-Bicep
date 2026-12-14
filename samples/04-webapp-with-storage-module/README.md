# Lab 4: Deploy a web app with a storage module

Use a reusable Bicep module to create storage resources, then deploy an Azure Web App that receives the module's outputs.

## Learning objectives

- Organize resources into a reusable Bicep module.
- Pass parameters to a module and consume its outputs.
- Review app settings and outputs from a multi-resource deployment.

## Estimated time

About 20-30 minutes, including the regional availability and quota checks. Azure provisioning can take additional time.

## Files

- `main.bicep` - main deployment for the module, App Service plan, and web app
- `main.bicepparam` - parameter values and template reference
- `modules/storage-with-container.bicep` - reusable storage account and container module
- `deploy-cli.sh` and `deploy.ps1` - optional deployment scripts

## Azure resources

The deployment creates a Standard_LRS storage account, a private blob container, a Linux Basic B1 App Service plan, and a Linux Web App running Node.js 22 LTS. The web app's settings receive the storage account and container names from the module outputs.

The storage module creates the data resources before the main template configures the web app with their names:

```mermaid
flowchart LR
    subgraph RG[Resource Group]
        M[storage module]
        SA[Storage account]
        BC[Blob container]
        ASP[App Service plan]
        WA[Web App]
    end
    M --> SA
    SA --> BC
    ASP --> WA
    SA -->|STORAGE_ACCOUNT_NAME| WA
    BC -->|STORAGE_CONTAINER_NAME| WA
```

## Cost and subscription

The Basic B1 App Service plan is paid compute and can continue to incur charges while the web app is stopped. Storage capacity, transactions, and data retrieval can also incur charges. Check [App Service pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/#pricing) and [Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/) for your region and subscription. Free credits or allowances are not guaranteed to cover usage.

Confirm that the intended subscription is selected before creating the resource group. Use the dedicated group `rg-bicep-lab4` below. If that name already exists, choose another group name and replace it in every command. Do not deploy into or delete a group that contains resources you need to keep.

## Required permissions

You need permission to create and delete the resource group and deploy storage and App Service resources. Contributor at subscription scope typically provides these permissions. If an administrator creates the group for you, you need deployment permissions such as Contributor on that group, and the administrator must handle group creation and deletion.

## Prerequisites

- Complete [Lab 1](../01-storage-account/README.md), [Lab 2](../02-storage-account-tags/README.md), [Lab 3](../03-storage-account-with-container/README.md), and the [first-deployment checklist](../../README.md#first-deployment-checklist).
- Azure CLI 2.53.0 or later and Bicep CLI 0.22.x or later.
- The repository cloned or downloaded, with a terminal open in this lab's folder.
- An Azure account signed in to the intended subscription.
- A region with Linux Basic B1 App Service availability and sufficient subscription quota. Use `az appservice list-locations --sku B1 --linux-workers-enabled --output table` to review supported regions; a listed region does not guarantee quota or capacity.

## Deploy

Check the active subscription and make sure the dedicated group name is unused. `az group exists` should return `false`.

```text
az account show --output table
az group exists --name rg-bicep-lab4
```

Create the group, validate the template and parameters, then deploy:

```text
az group create --name rg-bicep-lab4 --location eastus
az deployment group validate --resource-group rg-bicep-lab4 --parameters main.bicepparam
az deployment group create --name lab4-webapp --resource-group rg-bicep-lab4 --parameters main.bicepparam
```

The commands use Azure CLI and work in Bash or PowerShell. The parameter file's `using` statement points to `main.bicep`. If the B1 plan is not available in `eastus` for your subscription, use a supported region for the group and replace `eastus` above.

## Verify

Check the deployment state and outputs, then inspect the App Service plan and web app:

```text
az deployment group show --name lab4-webapp --resource-group rg-bicep-lab4 --query "{state:properties.provisioningState,outputs:properties.outputs}" --output json
az appservice plan list --resource-group rg-bicep-lab4 --query "[].{name:name,sku:sku.name}" --output table
az webapp list --resource-group rg-bicep-lab4 --query "[].{name:name,state:state,host:defaultHostName}" --output table
az resource list --resource-group rg-bicep-lab4 --query "[].{name:name,type:type}" --output table
```

Copy the `webAppName` from the deployment outputs and inspect the app settings:

```text
az webapp config appsettings list --name 'replace-with-web-app-name-from-output' --resource-group rg-bicep-lab4 --query "[?name=='STORAGE_ACCOUNT_NAME' || name=='STORAGE_CONTAINER_NAME']" --output table
```

## Expected result

The deployment state is `Succeeded`. Outputs include the storage account name, container name, web app name, and HTTPS URL. The resource lists show the B1 plan, web app, storage account, and container. The app settings query shows `STORAGE_ACCOUNT_NAME` and `STORAGE_CONTAINER_NAME`.

## Troubleshooting

- **`ResourceGroupNotFound`:** Check the selected subscription and group name, then create the dedicated group.
- **`AuthorizationFailed`:** Confirm the active subscription and ask an administrator to check your deployment permissions.
- **B1 plan is unavailable or quota is exceeded:** Check the selected region and App Service quota. Choose a supported region or ask your administrator about quota and capacity.
- **Web app name is unavailable:** Web App names are globally unique. Set an unused `webAppName` in `main.bicepparam` and retry validation.
- **Parameter file, module, or template error:** Run `az --version` and `az bicep version`, confirm both meet the prerequisites, and check the `using` path and module path.
- **Deployment fails after creating resources:** Inspect the deployment error, then remove the dedicated group if you do not plan to retry; the B1 plan can incur ongoing charges.

## Clean up

First confirm the active subscription and inspect the dedicated group. Deleting a resource group is irreversible and deletes all resources and data in it. Remove this group promptly when finished to stop the App Service plan charges.

```text
az account show --output table
az resource list --resource-group rg-bicep-lab4 --output table
az group delete --name rg-bicep-lab4
az group exists --name rg-bicep-lab4
```

Only delete the group if it is the dedicated lab group and contains nothing you need. Confirm the deletion when prompted. After it completes, `az group exists` should return `false`.

## Follow-up challenge

Change `containerName` in `main.bicepparam`, redeploy, and verify the container name in the outputs and web app settings. The previous container remains until you delete it or clean up the resource group.
