# Deploy Bicep with Azure PowerShell

This guide walks through deploying the first storage-account lab with Azure PowerShell. It covers the PowerShell `Az` cmdlets, not Azure CLI commands. If you prefer Azure CLI (including using it from a PowerShell terminal), see the [Azure CLI quick start](./Azure-CLI.md).

Before creating resources, read the [first-deployment checklist](./README.md#first-deployment-checklist) for subscription access, cost, and safe-cleanup guidance.

## Prerequisites

- An Azure subscription and permission to create a resource group, deploy resources into it, and delete it afterward. Ask your Azure administrator if you are unsure.
- [PowerShell 7 or later](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell) is recommended.
- Azure PowerShell (`Az`) **10.4.0 or later** and Bicep CLI **0.22.6 or later**. These versions support the `.bicepparam` files used by the labs.
- The repository downloaded or cloned to your computer.

## Install and verify the tools

Install the `Az` module for your current user:

```powershell
Install-Module -Name Az -Repository PSGallery -Scope CurrentUser
```

If PowerShell asks whether to install the NuGet provider or trust the PowerShell Gallery, review the prompt before confirming. To update an existing `Az` installation, run:

```powershell
Update-Module -Name Az
```

Check the installed module version:

```powershell
Get-Module -ListAvailable Az |
    Sort-Object Version -Descending |
    Select-Object -First 1 Name, Version
```

Azure PowerShell requires the standalone Bicep CLI; the copy managed by Azure CLI is not available to `Az` cmdlets. On Windows, install Bicep with:

```powershell
winget install -e --id Microsoft.Bicep
```

Close and reopen the terminal if `bicep` is not found, then verify:

```powershell
bicep --version
```

For other installation options or troubleshooting, see Microsoft's [Bicep installation guide](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install) and [Azure PowerShell installation guide](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell).

## Sign in and select a subscription

Sign in, list the subscriptions available to your account, and select the subscription you intend to use:

```powershell
Connect-AzAccount
Get-AzSubscription | Format-Table Name, Id, State
Set-AzContext -SubscriptionId '<subscription-id>'
Get-AzContext | Format-List Account, Subscription, Tenant, Environment
```

Replace `<subscription-id>` with the ID from `Get-AzSubscription`. Before continuing, confirm that `Get-AzContext` shows the correct subscription. If you have access to multiple Azure environments, make sure the displayed environment is also the one you expect.

## Deploy Lab 1

The first lab creates a storage account that can incur charges. Use a resource group dedicated to this practice deployment; deleting it in the cleanup step removes every resource and its data in that group.

Open a PowerShell terminal in the repository root and change to the first lab directory:

```powershell
Set-Location .\samples\01-storage-account
```

Choose a dedicated group name and region. Check first that the group name is not already in use in the selected subscription. If it exists, choose another name and use it in each command below:

```powershell
$resourceGroup = 'rg-bicep-powershell-demo'
$location = 'eastus'
Get-AzResourceGroup -Name $resourceGroup -ErrorAction SilentlyContinue
```

If the last command returns a group, do not deploy into or delete it; choose a different name. Otherwise, create the group:

```powershell
New-AzResourceGroup -Name $resourceGroup -Location $location
```

Validate the template and parameter values before deployment:

```powershell
Test-AzResourceGroupDeployment `
    -ResourceGroupName $resourceGroup `
    -TemplateParameterFile './main.bicepparam'
```

If validation reports errors, resolve them before proceeding. The parameter file's `using` statement identifies `main.bicep`, so pass the `.bicepparam` file with `-TemplateParameterFile`; do not also specify `-TemplateFile`.

Deploy the lab:

```powershell
New-AzResourceGroupDeployment `
    -Name 'first-bicep-lab' `
    -ResourceGroupName $resourceGroup `
    -TemplateParameterFile './main.bicepparam'
```

## Verify the deployment

Check that the deployment succeeded and review the storage-account outputs:

```powershell
$deployment = Get-AzResourceGroupDeployment `
    -Name 'first-bicep-lab' `
    -ResourceGroupName $resourceGroup

$deployment.ProvisioningState
$deployment.Outputs
Get-AzResource -ResourceGroupName $resourceGroup |
    Format-Table Name, ResourceType, Location
```

The provisioning state should be `Succeeded`. The outputs should include the storage account name and resource ID.

## Clean up

When you finish, confirm the selected subscription and inspect the resources in the dedicated group:

```powershell
Get-AzContext | Format-List Account, Subscription
Get-AzResource -ResourceGroupName $resourceGroup |
    Format-Table Name, ResourceType, Location
```

Only continue if this is the dedicated practice group and it contains no resources you need to keep. Removing a resource group is irreversible and deletes all resources and data in it:

```powershell
Remove-AzResourceGroup -Name $resourceGroup
```

Review the group name in the confirmation prompt before approving the deletion. After the operation completes, verify that it is gone:

```powershell
Get-AzResourceGroup -Name $resourceGroup -ErrorAction SilentlyContinue
```

No output means the group was removed. If deletion fails or the group remains, check the reported error and the [Azure resource-group deletion guidance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group).

## Troubleshooting

- **`Connect-AzAccount` or `Get-AzContext` shows the wrong subscription:** Run `Get-AzSubscription`, then `Set-AzContext -SubscriptionId '<subscription-id>'` and verify again.
- **`bicep` is not recognized:** Reopen the terminal after installation and run `bicep --version`. Azure CLI's `az bicep install` installs a separate CLI-managed copy and does not satisfy this Azure PowerShell prerequisite.
- **`.bicepparam` is rejected:** Check that Azure PowerShell is version 10.4.0 or later and Bicep CLI is version 0.22.6 or later. Confirm that the parameter file's `using` path points to an existing Bicep file.
- **Deployment is denied:** Check the selected subscription and ask an administrator to confirm that your role grants resource write access and permission to create resource-group deployments.
- **The resource group cannot be deleted:** Read the error. A resource lock or other dependency may prevent deletion; see Microsoft's [resource-group deletion guidance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group).

## Next steps

Continue with the [Bicep learning labs](./samples/README.md), or use the [Azure CLI guide](./Azure-CLI.md) if you want to run the included Azure CLI examples from PowerShell.
