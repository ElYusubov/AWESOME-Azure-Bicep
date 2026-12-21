# AWESOME Azure Bicep 💪

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)  [![Markdown Link Checker](https://github.com/ElYusubov/AWESOME-Azure-Bicep/actions/workflows/markdown-link-checker.yml/badge.svg)](https://github.com/ElYusubov/AWESOME-Azure-Bicep/actions/workflows/markdown-link-checker.yml) [![Copilot](https://github.com/ElYusubov/AWESOME-Azure-Bicep/actions/workflows/agents/copilot-pull-request-reviewer/badge.svg)](https://github.com/ElYusubov/AWESOME-Azure-Bicep/actions/workflows/agents/copilot-pull-request-reviewer)

A curated list of AWESOME blogs, videos, tips-and-tricks, codes, tools, and scripts.
Hand-picked tips and tricks to help you learn Azure Bicep and get you ready to start deploying Azure resources to your favorite environment(s).

> Community contributions are very welcome! Check out the [contribution guide](./CONTRIBUTING.md) and submit a **Pull Request** with your adds/removes/changes to the content!

## Start Here for Beginners

New to Bicep? Bicep lets you describe the Azure resources you want in a readable text file, then deploy them to Azure. Follow these four small labs in order to learn by doing.

### Before you start

Follow the [first-deployment checklist](#first-deployment-checklist) to prepare your environment, deploy Lab 1, and clean up.

### Set up and learn more

- [Azure CLI quick start](./Azure-CLI.md)
- [PowerShell quick start](./PowerShell.md)
- [Official Microsoft Learn Bicep paths](#microsoft-learn)
- [Official Bicep documentation](#official-docs)
- [Community Articles](#community-articles)

### First-deployment checklist

1. **Get access and review costs.** You need an active [Azure subscription](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account?icid=azurefreeaccount) and permission to create and delete a resource group. You also need permission to deploy resources and manage deployments within it; for example, the Contributor role at the appropriate scope typically provides these permissions. Ask your Azure administrator if you are unsure.

   Lab 1 creates a storage account that can incur charges. Lab 4 also creates a **paid B1 App Service plan** and may incur ongoing charges. Check [Azure pricing](https://azure.microsoft.com/pricing/) for your region and subscription before deploying; free credits or allowances are not guaranteed to cover usage.

2. **Get the samples.** On the [repository page](https://github.com/ElYusubov/AWESOME-Azure-Bicep), choose **Code > Download ZIP** and extract it, or clone the repository. Open a terminal in the extracted or cloned repository's root folder and enter the Lab 1 folder:

   ```text
   cd samples/01-storage-account
   ```

3. **Choose and set up one deployment tool.** The Azure CLI can run in Bash or PowerShell. Azure PowerShell is a separate set of `Az` cmdlets; the PowerShell examples in the lab READMEs and scripts currently use the Azure CLI.

   - **Azure CLI:** Follow the [Azure CLI quick start](./Azure-CLI.md) to install the CLI and Bicep. These labs use `.bicepparam` files, which require Azure CLI 2.53.0 or later and Bicep CLI 0.22.x or later. Check your versions and install Bicep if needed:

     ```text
     az --version
     az bicep install
     az bicep version
     ```

   - **Azure PowerShell:** Follow the [PowerShell quick start](./PowerShell.md) to install Azure PowerShell and the standalone Bicep CLI. For `.bicepparam` files, use Azure PowerShell 10.4.0 or later and Bicep CLI 0.22.x or later. Verify them in PowerShell:

     ```powershell
     Get-Module Az -ListAvailable | Select-Object Name, Version
     bicep --version
     ```

     Azure CLI's `az bicep install` does not install the standalone Bicep CLI needed by Azure PowerShell. See the [official installation guide](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install) if needed.

4. **Sign in and select the intended subscription.** Replace `<subscription-id>` with the ID shown in the list. Stop if the final command does not show the subscription you intend to use.

   Azure CLI:

   ```text
   az login
   az account list --output table
   az account set --subscription "<subscription-id>"
   az account show --output table
   ```

   Azure PowerShell:

   ```powershell
   Connect-AzAccount
   Get-AzSubscription
   Set-AzContext -SubscriptionId "<subscription-id>"
   Get-AzContext
   ```

5. **Create a dedicated resource group.** A resource group holds the lab resources. Use a new group only for practice: deleting it later removes *everything* in it. The commands below use `rg-bicep-first` in `eastus`; select a region available to your subscription. Before creating the group, check that its name is not already in use in the selected subscription. If it is, choose another name and replace `rg-bicep-first` throughout the remaining commands.

   Azure CLI: `az group exists --name rg-bicep-first` should return `false`.

   ```text
   az group create --name rg-bicep-first --location eastus
   ```

   Azure PowerShell: `Get-AzResourceGroup | Where-Object { $_.ResourceGroupName -eq 'rg-bicep-first' }` should return no group.

   ```powershell
   New-AzResourceGroup -Name rg-bicep-first -Location eastus
   ```

6. **Deploy Lab 1.** From the Lab 1 folder, run one command below. The parameter file refers to `main.bicep` and uses its default values. If the deployment fails, read the error and check your subscription and permissions. A failed deployment can still leave resources behind, so follow the cleanup step if you stop.

   Azure CLI:

   ```text
   az deployment group create --name first-bicep-lab --resource-group rg-bicep-first --parameters main.bicepparam
   ```

   Azure PowerShell:

   ```powershell
   New-AzResourceGroupDeployment -Name first-bicep-lab -ResourceGroupName rg-bicep-first -TemplateParameterFile ./main.bicepparam
   ```

7. **Verify the result.** The deployment should report `Succeeded` and output a storage account name and ID. Check the deployment and resource group in the [Azure portal](https://portal.azure.com/) or with the commands below.

   Azure CLI:

   ```text
   az deployment group show --name first-bicep-lab --resource-group rg-bicep-first --query "{state:properties.provisioningState,outputs:properties.outputs}"
   az storage account list --resource-group rg-bicep-first --output table
   ```

   Azure PowerShell:

   ```powershell
   Get-AzResourceGroupDeployment -Name first-bicep-lab -ResourceGroupName rg-bicep-first
   Get-AzResource -ResourceGroupName rg-bicep-first
   ```

8. **Clean up when finished.** First confirm the selected subscription and group name, and ensure the group contains only resources you are happy to delete. The following permanently deletes the group and all its resources, including data. Do not delete a shared or existing group.

   Azure CLI:

   ```text
   az group delete --name rg-bicep-first
   az group exists --name rg-bicep-first
   ```

   Confirm the deletion when prompted. Once deletion finishes, the second command should return `false`.

   Azure PowerShell:

   ```powershell
   Remove-AzResourceGroup -Name rg-bicep-first
   Get-AzResourceGroup | Where-Object { $_.ResourceGroupName -eq 'rg-bicep-first' }
   ```

   Confirm the deletion when prompted. Once it finishes, the second command should return no group. Check the Azure portal if deletion fails or a resource remains.

### Learn Bicep with four hands-on labs

Start with the [Bicep learning lab guide](./samples/README.md). Each lab has its own instructions, Bicep file, parameter file, and deployment scripts.

1. **Create a storage account** — [Open Lab 1](./samples/01-storage-account). Learn how a Bicep file names a resource, accepts an input (`param`), and returns a result (`output`).

   **Try it:** Change a parameter and deploy again.

2. **Add tags** — [Open Lab 2](./samples/02-storage-account-tags). Learn how to set labels on a resource and use a variable (`var`) to group tag values.

   **Try it:** Change the environment from `dev` to `test` and check the tags.

3. **Add a blob container** — [Open Lab 3](./samples/03-storage-account-with-container). Learn how to deploy related resources and connect a child resource to its parent with `parent`.

   **Try it:** Change the container name and deploy again.

4. **Build a web app with a module** — [Open Lab 4](./samples/04-webapp-with-storage-module). Learn how to put reusable resources in a separate Bicep file (a module), pass values to it, and use the values it returns.

   **Try it:** Trace how the storage module’s outputs are used by the web app.

### How to use each lab

1. Read the lab's README and look through its `.bicep` and `.bicepparam` files.
2. Deploy it with the Azure CLI or PowerShell script.
3. Make the suggested change, deploy again, and check what changed in Azure.

Use a test resource group for practice. Delete it when you finish to avoid leaving resources that may incur charges.

## Table Of Contents

- [AWESOME Azure Bicep 💪](#awesome-azure-bicep-)
  - [Start Here for Beginners](#start-here-for-beginners)
  - [Table Of Contents](#table-of-contents)
  - [Official](#official)
    - [Microsoft Learn](#microsoft-learn)
    - [Official Docs](#official-docs)
    - [Official Videos](#official-videos)
    - [Announcements and Articles](#announcements-and-articles)
    - [Official Repositories](#official-repositories)
  - [Community](#community)
    - [Community Videos](#community-videos)
    - [Community Podcasts](#community-podcasts)
    - [Community Books](#community-books)
    - [Community Courses](#community-courses)
    - [Community Articles](#community-articles)
    - [Community Tools](#community-tools)
    - [Community Repositories](#community-repositories)
    - [Community Forums](#community-forums)

## Official

> Links below are from official Microsoft sources, websites, and channels.

### Microsoft Learn

[Back To Top](#table-of-contents)

- [Option 1: Deploy Azure resources by using Bicep and Azure Pipelines](https://docs.microsoft.com/en-us/learn/paths/bicep-azure-pipelines/?WT.mc_id=AZ-MVP-5004750)
- [Option 2: Deploy Azure resources by using Bicep and GitHub Actions](https://docs.microsoft.com/en-us/learn/paths/bicep-github-actions/?WT.mc_id=AZ-MVP-5004750)
- [Part 1: Fundamentals of Bicep](https://docs.microsoft.com/en-us/learn/paths/fundamentals-bicep/?WT.mc_id=AZ-MVP-5004750)
- [Part 2: Intermediate Bicep](https://docs.microsoft.com/en-us/learn/paths/intermediate-bicep/?WT.mc_id=AZ-MVP-5004750)
- [Part 3: Advanced Bicep](https://docs.microsoft.com/en-us/learn/paths/advanced-bicep/?WT.mc_id=AZ-MVP-5004750)

### Official Docs

[Back To Top](#table-of-contents)

- [Add linter settings in the Bicep config file](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-config-linter?WT.mc_id=AZ-MVP-5004750)
- [Best practices for Bicep](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/best-practices/?WT.mc_id=AZ-MVP-5004750)
- [Bicep documentation](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/?WT.mc_id=AZ-MVP-5004750)
- [Bicep file structure and syntax](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/file/?WT.mc_id=AZ-MVP-5004750)
- [Configure your Bicep environment](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-config/?WT.mc_id=AZ-MVP-5004750)
- [Comparing JSON and Bicep for templates](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/compare-template-syntax?WT.mc_id=AZ-MVP-5004750)
- [Create private registry for Bicep modules](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/private-module-registry?tabs=azure-powershell&WT.mc_id=AZ-MVP-5004750)
- [Deploy Bicep files from Azure Cloud Shell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cloud-shell?tabs=azure-cli&WT.mc_id=AZ-MVP-5004750)
- [Deploy resources with Bicep and Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-powershell/?WT.mc_id=AZ-MVP-5004750)
- [Frequently asked questions for Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/frequently-asked-questions?WT.mc_id=AZ-MVP-5004750)
- [How to deploy resources with Bicep and Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli/?WT.mc_id=AZ-MVP-5004750)
- [Install Bicep tools](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/install/?WT.mc_id=AZ-MVP-5004750)
- [Migrate to Bicep](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/migrate/?WT.mc_id=AZ-MVP-5004750)
- [Official Azure Bicep Releases](https://github.com/Azure/bicep/releases/)
- [Project Bicep - an ARM DSL](https://github.com/Azure/bicep)
- [Publish Bicep modules to private module registry](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/quickstart-private-module-registry?tabs=azure-cli&WT.mc_id=AZ-MVP-5004750)
- [Quickstart: Intro to Bicep with Web App and DB](https://azure.github.io/AppService/2021/07/23/Quickstart-Intro-to-Bicep-with-Web-App-plus-DB.html)
- [Set scope for extension resources in Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/scope-extension-resources?WT.mc_id=AZ-MVP-5004750)
- [Understand the structure and syntax of Bicep files](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/file?WT.mc_id=AZ-MVP-5004750)
- [What is Bicep?](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview/?WT.mc_id=AZ-MVP-5004750)

### Official Videos

[Back To Top](#table-of-contents)

- [ALZ IaC Accelerator: Deploy Azure Landing Zone with IaC](https://www.youtube.com/watch?v=-X9P8VE94Po)
- [Beyond the Basics - Growing into a Bicep Power user via Modules, Debugging & AI-Assisted IaC](https://www.youtube.com/live/y7G7aXwe6QY?si=Bc_61MgQ9glLoYOQ)
- [Best practices for Infrastructure as Code CI / CD on Azure](https://www.youtube.com/watch?v=zdKxk6Bu-nU)
- [Bicep Community Calls & Azure Deployment & Governance Channel](https://www.youtube.com/channel/UCZZ3-oMrVI5ssheMzaWC4uQ/videos)
- [Build 2025 - Optimize Your Infrastructure as Code: Build Once, Deploy Anywhere](https://www.youtube.com/watch?v=wfLNifO0-Cs)
- [Building Secure, Well‑Architected Azure Workloads with Azure Verified Modules and GitHub Copilot](https://www.youtube.com/watch?v=QBqRAMVTmwE)
- [Deployment Stacks: Getting Started](https://www.youtube.com/watch?v=ckjfFcgpapc)
- [How to use Azure Bicep for developing ARM templates | Azure Tips and Tricks](https://youtu.be/atWVFV7Y4vY)
- [Learn everything about the next generation of ARM Templates](https://www.youtube.com/watch?v=sc1kJfcRQgY&t=6s)
- [Learn Live - Build your first Bicep template](https://www.youtube.com/live/jncLNpZzDz0?feature=shared)
- [Level up your skills with Bicep!](https://devblogs.microsoft.com/devops/level-up-your-skills-with-bicep/)

### Announcements and Articles

[Back To Top](#table-of-contents)

- [Announcing GA of Bicep templates support for Microsoft Entra ID resources](https://devblogs.microsoft.com/identity/bicep-templates-for-microsoft-entra-id-resources-is-ga/)
- [Azure Pipelines for Bicep Tasks](https://marketplace.visualstudio.com/items?itemName=piraces.bicep-tasks)
- [Comparing JSON and Bicep for templates](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/compare-template-syntax?WT.mc_id=AZ-MVP-5004750)
- [Decompiling ARM template JSON to Bicep](https://docs.microsoft.com/en-us/azure/azure-resource-manager/bicep/decompile?tabs=azure-cli&WT.mc_id=AZ-MVP-5004750)
- [What-If for Azure Deployment Stacks](https://techcommunity.microsoft.com/blog/AzureGovernanceandManagementBlog/now-generally-available-what-if-for-azure-deployment-stacks/4547614)

### Official Repositories

[Back To Top](#table-of-contents)

- [AKS Bicep Accelerator](https://github.com/Azure/Aks-Construction)
- [Azure Landing Zones (ALZ) - Bicep](https://github.com/Azure/ALZ-Bicep)
- [Azure Spring Apps Reference Architecture - Bicep template](https://github.com/Azure/azure-spring-apps-landing-zone-accelerator/tree/main/Scenarios/ASA-Secure-Baseline/Bicep)
- [Azure Verified Modules (AVM)](https://github.com/Azure/Azure-Verified-Modules)
- [Bicep Authoring Devcontainer](https://github.com/Azure/vscode-remote-try-bicep)
- [Bicep Registry Modules](https://github.com/Azure/bicep-registry-modules)
- [Bicep samples for documentation](https://github.com/Azure/azure-docs-bicep-samples)
- [Bicep Testing Framework (BenchPress)](https://github.com/Azure/benchpress)
- [Bicep type definitions for ARM resources](https://github.com/Azure/bicep-types-az)
- [Common Azure Resource Modules Library (CARML)](https://github.com/Azure/ResourceModules)
- [Microsoft Graph Bicep extension (public preview)](https://github.com/microsoftgraph/msgraph-bicep-types)
- [Project Bicep - an ARM DSL](https://github.com/Azure/bicep)
- [PSRule for Azure - A suite of rules to test Azure resources and Infrastructure as Code (IaC) using PSRule, including Bicep syntax](https://github.com/Azure/PSRule.Rules.Azure)
- [Template Best Practice Analyzer (BPA)](https://github.com/Azure/template-analyzer)
- [Trainer-Demo-Deploy Catalog](https://microsoftlearning.github.io/trainer-demo-deploy/)

## Community

> Links below are from community sources, websites, and channels.

### Community Videos

[Back To Top](#table-of-contents)

- [ARM (and Bicep) Template Masterclass](https://youtube.com/playlist?list=PLeh9xH-kbPPY9aXCmZfvh1l3lYn3R4PLu)
- [Azure Bicep: Get Up and Running](https://youtu.be/xF1wlYH1QrI)
- [Azure Spring Clean 2022 - Bicep Registry](https://youtu.be/anDFspqUryk)
- [Bicep for Real](https://youtube.com/playlist?list=PLeh9xH-kbPPY-6hUKuLKhFu_w2tKFVpl3)
- [Bicep vs Terraform - A fair and balanced comparison](https://youtu.be/3lTrIgTJ9yc)
- [Build your first Azure Bicep Template](https://youtu.be/yTMYp2cR_Bg)
- [Building Infrastructure as Code (IaC) with Azure Bicep: Part 1](https://www.linkedin.com/learning/building-infrastructure-as-code-iac-with-azure-bicep-part-1/learning-azure-bicep)
- [Building Infrastructure-as-Code (IaC) with Azure Bicep: Part 2](https://www.linkedin.com/learning/building-infrastructure-as-code-iac-with-azure-bicep-part-2/learning-azure-bicep)
- [Combining the power of Azure Verified Modules and private modules in a hybrid setup](https://www.youtube.com/watch?v=_yTMhDb9IPw)
- [Day 5 - Data Types in Azure Bicep](https://youtu.be/wUvoVfMClPU?feature=shared)
- [Day 9 - Master Functions & Operators in Azure Bicep](https://youtu.be/4wOc2r33kEs?feature=shared)
- [Day 15 - Deploying a solution in Azure using Bicep to investigate Network Anomalies by Dave Rendon](https://youtu.be/mQ8MhKlLEFQ)
- [Day 15 - Let's flex our Biceps to help Santa by Marco Obinu](https://youtu.be/JFBul3x_1xU)
- [Day 16 - Twelve features of Bicep – Christmas edition with Esther Barthel and Freek Berson](https://youtu.be/NmVbq6xLAuc)
- [Day 24 - Arm your Bicep with D(i)SC - how to make your life easier while building new environments - 2021](https://youtu.be/fg9N-LVPzu0)
- [Deployment Stacks Deep Dive - John Savill](https://youtu.be/d1AE8qLwBYw?feature=shared)
- [Embrace Infrastructure as Code Right Now With Azure Bicep - Nashville Azure Users Group - Feb 18, 2022](https://youtu.be/lpCHYNP50Bw)
- [EP7: Getting Started with Azure Bicep - Tutorial](https://www.youtube.com/watch?v=Vux7kvB-i-E)
- [From Code to Cloud: CI/CD Workflows for Bicep That Scale - Infrastructure as Code User Group Oslo - Jul 2, 2025](https://www.youtube.com/watch?v=NLaSm82xOkI)
- [Getting Started with Azure Bicep](https://www.youtube.com/watch?v=77AfsFzTsI4)
- [Introduction to Azure Bicep: Creating and Deploying Resources](https://www.linkedin.com/learning/introduction-to-azure-bicep-creating-and-deploying-resources/the-strength-of-azure-bicep)
- [Mert to the Future #10 - Using Bicep to Create Your Azure Data Solution with Heini Ilmarinen](https://youtu.be/x7scP0xFoqo)
- [Policy as Code with Bicep for Enterprise Scale](https://www.youtube.com/live/qpnMJXw6pIg?si=iOEqFlZfkhLV_v5o)
- [Project Bicep Azure Infrastructure as Code (ARM Template Alternative) - Feb 22, 2021](https://youtu.be/F1zzrnXQwKU)
- [The Future of AKS Monitoring: Trends and Tools You Can’t Ignore with Azure Bicep](https://youtu.be/_ccBwo7kJOA?si=da0XixXjd5hBPJes)
- [Transforming ARM into Azure Bicep](https://youtu.be/T2-bm_gmLCI)
- [Understanding and Using Project BICEP - The NEW Azure Deployment Technology](https://youtu.be/_yvb6NVx61Y)

### Community Podcasts

[Back To Top](#table-of-contents)

- [Azure Greg chats to Elkhan Yusubov about Bicep, Cloud Marathoner and Cloud Journey](https://www.youtube.com/live/798YR9dRNmU)
- [Azure Greg chats to Freek Berson about Bicep and covers 3 exciting new features](https://www.youtube.com/live/E-j022nCRFM)
- [Episode 21: Bicep with Alex Frankel](https://unhandledexceptionpodcast.com/posts/0021-bicep/)
- [How to deploy an SAP system using Azure Bicep](https://podcasts.apple.com/gb/podcast/71-the-one-with-bicep-and-looking-at-cee-jan-tretina/id1531372929?i=1000544576527)

### Community Books

[Back To Top](#table-of-contents)

- [Azure Bicep - Zero to Hero](https://leanpub.com/azurebicep)
- [Azure Infrastructure as Code - With ARM templates and Bicep](https://www.manning.com/books/azure-infrastructure-as-code)
- [Getting started with Bicep: Infrastructure as code](https://www.amazon.com/Getting-started-Bicep-Infrastructure-Azure-ebook/dp/B0984MQY2N)
- [Infrastructure as Code with Azure Bicep](https://www.amazon.com/Infrastructure-Code-Azure-Bicep-complexities-ebook/dp/B09MFY582M/ref=pd_sim_sccl_1_1/138-4991526-2637316?pd_rd_w=Ehtas&pf_rd_p=262acb63-b997-4c81-83bd-9526eab7f618&pf_rd_r=51E2ZEVXM761ECZB2KYP&pd_rd_r=6566e50e-20b8-48dc-a42f-e45c27058abd&pd_rd_wg=JzrfD&pd_rd_i=B09MFY582M&psc=1)

### Community Courses

[Back To Top](#table-of-contents)

- [Build custom Bicep extensions with Bicep Local Deploy](https://www.idontlikeai.dev/courses/build-custom-bicep-extensions-with-bicep-local-deploy/)
- [Creating your first Bicep Local Deploy extension](https://www.idontlikeai.dev/courses/build-custom-bicep-extensions-with-bicep-local-deploy/creating-your-first-bicep-local-deploy-extension/)
- [Documentation and publishing Bicep Local Deploy extension](https://www.idontlikeai.dev/courses/build-custom-bicep-extensions-with-bicep-local-deploy/documentation-and-publishing-bicep-local-deploy-extension/)
- [Introduction to Bicep Local Deploy extensions](https://www.idontlikeai.dev/courses/build-custom-bicep-extensions-with-bicep-local-deploy/introduction-to-bicep-local-deploy-extensions/)
- [Testing your Bicep Local Deploy extension](https://www.idontlikeai.dev/courses/build-custom-bicep-extensions-with-bicep-local-deploy/testing-your-bicep-local-deploy-extension/)
  
### Community Articles

[Back To Top](#table-of-contents)

- [5 Cool Things about Azure Bicep templates](https://www.techielass.com/5-cool-things-about-azure-bicep-templates/)
- [6-Part Bicep Deployment Series](https://www.nathannellans.com/post/all-about-bicep-deploying-bicep-files)
- [A Bicep linting action for GitHub](https://msftplayground.com/2025/01/bicep-linting-action)
- [Addressing configuration drift using Deployment Stacks](https://insight-services-apac.github.io/2023/12/20/deployment-stacks)
- [Agent Skills for Azure Bicep with GitHub Copilot: From Manual Work to Automated Workflows](https://johnlokerse.dev/2026/02/02/agent-skills-for-azure-bicep-with-github-copilot-from-manual-work-to-automated-workflows/)
- [Apply Azure naming convention using Bicep functions](https://ronaldbosma.github.io/blog/2024/06/05/apply-azure-naming-convention-using-bicep-functions/)
- [ARM Templates Or Azure Bicep — What Should I Use?](https://medium.com/codex/arm-templates-or-azure-bicep-what-should-i-use-14e8662d3f27)
- [Assign Microsoft Graph permissions using Azure Bicep](https://cloudtips.nl/assign-microsoft-graph-permissions-using-azure-bicep-740f0e6214c5)
- [Automate Microsoft Graph Tasks with Azure Container App Jobs](https://cloudtips.nl/automate-microsoft-graph-tasks-with-azure-container-app-jobs-%EF%B8%8F-f0ee4d5ba658/)
- [Automating Certificate Management with keyvault-acme](https://blog.builtwithcaffeine.cloud/posts/iac-keyvault-acme/)
- [Azure best practice for Bicep with PSRule](https://rios.engineer/azure-spring-clean-azure-best-practice-for-bicep-with-psrule/)
- [Azure Bicep Deployment with Deployment Stacks](https://luke.geek.nz/azure/Azure-Bicep-Deployment-with-Deployment-Stacks/)
- [Azure Bicep lambda expressions](https://johnlokerse.dev/2022/09/26/azure-bicep-lambda-expressions/)
- [Azure Bicep nullability operators explained](https://johnlokerse.dev/2024/06/10/azure-bicep-nullability-operators-explained/)
- [Azure Bicep optional module names explained](https://johnlokerse.dev/2025/04/01/azure-bicep-optional-module-names-explained/)
- [Azure Bicep Playground: Transitioning from ARM templates into Bicep](https://medium.com/codex/azure-bicep-playground-transitioning-from-arm-templates-into-bicep-5c10c864c863)
- [Azure Bicep posts on Cloud Marathoner's Journey](https://thecloudmarathoner.com/index.php/category/azure-bicep/)
- [Azure Bicep Snapshots – Test and Validate Your Code and Deployments](https://cloudadministrator.net/2026/02/18/azure-bicep-snapshots-test-and-validate-your-code-and-deployments/)
- [Azure Bicep Tips & Tricks](https://johnlokerse.dev/2023/09/11/azure-bicep-tips-tricks/)
- [Azure Bicep: Deploy a virtual machine with Office pre-installed](https://blog.azinsider.net/azure-bicep-deploy-a-virtual-machine-with-office-pre-installed-c7f329e3e2dc)
- [Azure Bicep: Update Management - Maintenance Configuration](https://blog.builtwithcaffeine.cloud/posts/aum-maintenance-configuration-bicep/)
- [Azure Blueprints are dead: long live Specs and Stacks?](https://azurescholar.cloud/azure-blueprints-are-dead-long-live-specs-and-stacks)
- [Azure Budgets leveraging Bicep Registries](https://blog.johnfolberth.com/azure-budgets-leveraging-bicep-registries/)
- [Azure Deployment Stacks: Zero to Hero 🦾❤️](https://rios.engineer/azure-deployment-stacks-zero-to-hero-🦾❤%EF%B8%8F/)
- [Azure Deployment Stacks: Linking Azure Deployment Stacks: Overcoming ARM Size Limits and Managing Dependencies](https://under-ctrl.com/posts/azure-deployment-stacks-arm-limits-p-1/)
- [Azure Deployment Stack What-If Previewing Template and Lifecycle Changes](https://mmachniak.net/2026/08/30/azure-stack-deployment-what-if/)
- [Azure Policy Definition to Enforce IaC and Restrict Click Ops](https://blog.tyang.org/2026/08/12/policy-enforce-iac-restrict-click-ops)
- [Azure Service Groups as Code: Vending the Multiverse With Bicep](https://www.devjev.nl/posts/2025/azure-service-groups-as-code-vending-the-multiverse-with-bicep/)
- [Azure Service Groups for Flexible Resource Organization](https://cloudtips.nl/azure-service-groups-for-flexible-resource-organization-ade1cad9bffe)
- [Azure Verified Modules and private modules: a powerful combo](https://azurescholar.cloud/azure-verified-modules-and-private-modules-a-powerful-combo)
- [Behind the scenes of Bicep.LocalDeploy: A Developer's Guide](https://www.idontlikeai.dev/behind-the-scenes-of-bicep-localdeploy-a-developers-guide/)
- [Bicep for Graph resources](https://msftplayground.com/2025/01/bicep-for-graph-resources)
- [Bicep optional parameters: ?, .? and ?? with conditional resources](https://runbook-lab.pages.dev/posts/bicep-optional-parameters-null-safe-conditional-resources/)
- [Bicep pattern parameter](https://msftplayground.com/2025/09/bicep-pattern-parameter)
- [Bringing 'statefulness' to Azure Bicep in Pull Requests](https://blog.insight-services-apac.dev/2025/12/04/azure-bicep-snapshot-as-tf-state-like)
- [Build a Custom Extension for Bicep](https://msftplayground.com/2025/09/bicep-custom-extension)
- [Building our new Azure Data Landing Zone IP](https://insight-services-apac.github.io/2023/12/21/rapid-build-of-dlz-ip)
- [Chaining Bicep Deployments using Outputs and Stage Dependencies in Azure Pipelines](https://johnlokerse.dev/2025/01/20/chaining-bicep-deployments-using-outputs-and-stage-dependencies-in-azure-pipelines/)
- [Chicken and the Egg: How to Handle Bicep Interdependencies](https://blog.johnfolberth.com/chicken-and-the-egg-how-to-handle-bicep-interdependencies/)
- [CloudInit in Azure: Zero-Touch Automation with Bicep](https://blog.builtwithcaffeine.cloud/posts/azure-cloudinit-automation/)
- [Connect Microsoft AI Shell to Azure OpenAI Service with Azure Bicep](https://www.techielass.com/connect-ai-shell-azure-openai-guide/)
- [Control your Azure Bicep deployment flow with the fail function](https://johnlokerse.dev/2025/05/06/control-your-azure-bicep-deployment-flow-with-the-fail-function/)
- [Convert ARM templates to Azure Bicep](https://johnlokerse.dev/2022/02/20/convert-arm-templates-to-azure-bicep/)
- [Create your first Azure Bicep template](https://www.techielass.com/create-your-first-azure-bicep-template/)
- [Create your own custom extension for Azure Bicep](https://johnlokerse.dev/2025/10/20/create-your-own-custom-extension-for-azure-bicep/)
- [Create your own function in Azure Bicep with user-defined functions](https://johnlokerse.dev/2024/03/18/create-your-own-function-in-azure-bicep-with-user-defined-functions/)
- [Creating an Azure Landing Zone using Bicep - Part 1](https://insight-services-apac.github.io/2023/12/15/azure-landing-bicep1)
- [Creating an Azure Landing Zone using Bicep - Part 2](https://insight-services-apac.github.io/2023/12/18/azure-landing-bicep2)
- [Creating Reusable Infrastructure as Code Part 2: Creating Modules with Azure Bicep](https://samcogan.com/creating-modules-with-azure-bicep/)
- [Custom Azure Bicep chat modes for GitHub Copilot](https://johnlokerse.dev/2025/09/08/custom-azure-bicep-chat-modes-for-github-copilot/)
- [Deduplicate Azure Bicep Parameter Files with Extendable Parameters](https://johnlokerse.dev/2026/08/03/deduplicate-azure-bicep-parameter-files-with-extendable-parameters/)
- [Deploy and Configure a Windows VM with Bicep and DSC v3](https://mmachniak.net/2026/05/21/bicep-and-dscv3-deploy-and-configure/)
- [Deploy Azure Arc resources on Azure Local with Azure Bicep](https://cloudtips.nl/deploy-azure-arc-resources-on-azure-local-with-azure-bicep-e16148963e5c)
- [Deploy Azure Bicep using GitHub Actions](https://www.techielass.com/deploy-azure-bicep-using-github-actions/)
- [Deploy Azure Infrastructure with Azure Bicep](https://www.kallemarjokorpi.fi/blog/deploy-azure-infrastructure-with-azure-bicep.html)
- [Deploy Azure Lab Services using Azure Bicep](https://blog.azinsider.net/deploy-azure-lab-services-using-azure-bicep-9fc0fa877446)
- [Deploy Azure Virtual Desktop using DevOps Pipelines and Bicep](https://blog.poffers.cloud/posts/2025-01-avd-image-posts/setup-avd-environment-infrastructure_as_code/)
- [Deploy and Configure a Windows VM with Bicep and DSC v3](https://mmachniak.net/2026/05/21/bicep-and-dscv3-deploy-and-configure/)
- [Deploy Microsoft Security Copilot using Azure Bicep](https://cloudtips.nl/deploy-microsoft-security-copilot-using-azure-bicep-1c59c059e17b)
- [Deploy Ubuntu VM with Prometheus and Grafana using Bicep Language](https://blog.azinsider.net/deploy-ubuntu-vm-with-prometheus-and-grafana-using-bicep-language-ca8164650482)
- [Deploying A2A API in API Management with Azure Bicep](https://cloudadministrator.net/2026/02/05/deploying-a2a-api-in-api-management-with-azure-bicep/)
- [Deploying Azure Bicep using GitHub Actions](https://thomasthornton.cloud/2021/04/12/deploying-azure-bicep-using-github-actions/)
- [Deploying Azure Bicep using GitHub Actions + Linting and validating](https://cloudtips.nl/deploying-azure-bicep-via-github-actions-3cc2d6025948/)
- [Deployment Stacks and the Protection That Doesn’t Survive a Move](https://awood.tech/azure-deployment-stacks-deny-settings-move-gap/)
- [Deployment Stacks for Bicep are awesome: a full walkthrough & sneak peek and of what's coming soon](https://www.linkedin.com/pulse/deployment-stacks-bicep-awesome-full-walkthrough-sneak-freek-berson/)
- [Distributing Bicep Modules with Token-Based Access Using ACR](https://pixelrobots.co.uk/2026/07/distributing-bicep-modules-with-token-based-access-using-acr/)
- [Eliminate old API versions in your Azure Bicep templates](https://rios.engineer/eliminate-old-api-versions-in-your-azure-bicep-templates/)
- [Enhance objects with User-Defined Types in Azure Bicep](https://johnlokerse.dev/2023/11/06/enhance-objects-with-user-defined-types-in-azure-bicep/)
- [Enhance the readability of Azure Bicep templates with these tips](https://johnlokerse.dev/2024/09/03/enhance-the-readability-of-azure-bicep-templates-with-these-tips/)
- [Ensuring SQL Server Compliance with Bicep and Azure Policy](https://sqlstad.nl/posts/2025/ensuring-sql-server-compliance-with-bicep-and-azure-policy/)
- [Experiment, Prototype, and Validate Azure Bicep with the Bicep Console](https://johnlokerse.dev/2025/12/01/experiment-prototype-and-validate-azure-bicep-with-the-bicep-console/)
- [Exploring the Bicep test framework](https://msftplayground.com/2024/12/exploring-bicep-test-framework)
- [From Azure Bicep template to Azure resource](https://johnlokerse.dev/2024/07/15/from-azure-bicep-template-to-azure-resource/)
- [From Prompt to Bicep: GitHub Copilot for Azure in Action](https://johnlokerse.dev/2025/06/30/from-prompt-to-bicep-github-copilot-for-azure-in-action/)
- [Generate Bicep parameters with Azure CLI or Visual Studio Code](https://johnlokerse.dev/2022/07/26/generate-bicep-parameters-with-azure-cli-or-visual-studio-code/)
- [Generate Azure Bicep documentation with PSDocs!](https://cloudtips.nl/generate-azure-bicep-documentation-with-psdocs-3dd2fb2b484e)
- [Get a consistent Azure naming convention with Bicep modules](https://4bes.nl/2021/10/10/get-a-consistent-azure-naming-convention-with-bicep-modules/)
- [Getting started with Azure Bicep - techielass](https://www.techielass.com/getting-started-with-azure-bicep/)
- [Getting Started with Bicep's JSON-RPC Library: A Practical Guide](https://www.idontlikeai.dev/getting-started-with-biceps-json-rpc-library-a-practical-guide/)
- [Getting started with Project Bicep for Azure ARM](https://msftplayground.com/2020/10/getting-started-with-project-bicep-for-azure-arm/)
- [Getting started with Deployment Stacks](https://msftplayground.com/2023/12/getting-started-with-deployment-stacks/)
- [Handle Secrets with Special Characters Like a Pro](https://blog.builtwithcaffeine.cloud/posts/passing-secrets-with-special-characters/)
- [Hardening parameter inputs on Azure Bicep files](https://thecloudmarathoner.com/index.php/2021/10/22/hardening-parameter-inputs-on-azure-bicep-files/)
- [How to deploy Azure Policy with Bicep](https://andrewmatveychuk.com/how-to-deploy-azure-policy-with-bicep/)
- [How to easily developer your first Bicep Local Deploy extension with Bicep.LocalDeploy.Templates](https://www.idontlikeai.dev/how-to-easily-developer-your-first-bicep-local-deploy-extension-with-bicep-localdeploy-templates/)
- [Implement Scaling plans for Azure Virtual Desktop using Bicep](https://blog.poffers.cloud/posts/2025-01-avd-image-posts/implement-scalingplans-using-biciep-for-azure-virtual-desktop/)
- [Import and Export feature across Bicep Templates](https://insight-services-apac.github.io/2023/12/22/export-import)
- [Improve code generation with custom instructions for GitHub Copilot](https://johnlokerse.dev/2024/11/11/improve-code-generation-with-custom-instruction-for-github-copilot/)
- [Introducing the “Helm Install Command” Bicep Module: Streamlining AKS bootstrapping](https://pixelrobots.co.uk/2024/01/introducing-the-helm-install-command-bicep-module-streamlining-aks-bootstrapping/)
- [Introduction to Azure Bicep roleDefinitions() function](https://cloudadministrator.net/bicep-role-definitions-function/bicep-this-exists-function/)
- [Keep Hackers Out with Multi-User Authorization for Azure Backups using Azure Bicep](https://cloudtips.nl/keep-hackers-out-with-multi-user-authorization-for-azure-backups-dd4d7c0d3257)
- [Landing Zones as Code: Modern Azure Foundations with GitOps](https://azurescholar.cloud/landing-zones-as-code-modern-azure-foundations-with-gitops)
- [Learning Infrastructure as Code (IaC): Environment Setup](https://blog.builtwithcaffeine.cloud/posts/iac-bicep-environment-setup/)
- [Learning Infrastructure as Code (IaC): Variables vs Parameters](https://blog.builtwithcaffeine.cloud/posts/iac-bicep-variables-and-parameters/)
- [Mastering CIDRs With Azure Bicep](https://luke.geek.nz/azure/Working-with-CIDR-Azure-Bicep/)
- [Monitoring canceled Azure Subscriptions](https://cloudadministrator.net/2025/03/12/monitoring-canceled-azure-subscriptions/)
- [Microsoft Entra ID Governance — Automating Privileged Identity Management in Azure Landing Zones](https://cloudtips.nl/microsoft-entra-id-governance-automating-privileged-identity-management-in-azure-landing-zones-33327c1b4f6c/)
- [Microsoft Entra Kerberos authentication for Cloud-only Identities on Azure Files SMB](https://cloudtips.nl/microsoft-entra-kerberos-authentication-for-cloud-only-identities-on-azure-files-smb-%EF%B8%8F-8bc9465b0b6c/)
- [Microsoft.Graph - Custom Bicep Modules](https://blog.builtwithcaffeine.cloud/posts/bicep-microsoft-graph-custom-modules/)
- [Microsoft.Graph - Custom Security Group Module](https://blog.builtwithcaffeine.cloud/posts/msgraph-custom-module/)
- [Microsoft.Graph - Custom User Module - Including B2B Guest Accounts](https://blog.builtwithcaffeine.cloud/posts/msgraph-bicep-guest-user-lookup/)
- [Native Bicep deployments using Bicep's CLI](https://www.idontlikeai.dev/native-bicep-deployments-using-biceps-cli/)
- [New ALZ Accelerator: lessons learned](https://azurescholar.cloud/new-alz-accelerator-lessons-learned)
- [Passing Resources between Azure Bicep modules](https://cloudadministrator.net/2025/03/06/passing-resources-between-azure-bicep-modules/)
- [Pester Unit Tests for Azure Bicep Modules](https://rios.engineer/pester-unit-tests-for-azure-bicep-modules/)
- [Power Azure Bicep with Best Practices Using GitHub Copilot](https://cloudtips.nl/power-azure-bicep-with-best-practices-using-github-copilot-835716b15546)
- [Power Up Your Infrastructure with Bicep Extensions](https://msftplayground.com/2025/09/bicep-extensions)
- [Practical Use of this.exists() and this.existingResource() in Azure Bicep](https://cloudadministrator.net/bicep-this-exists-function/bicep-this-exists-function/)
- [Project Bicep: ARM Templates Re-Imagined](https://samcogan.com/project-bicep-arm-templates-re-imagined/)
- [Reusability with export and import in Azure Bicep](https://johnlokerse.dev/2024/01/08/reusability-with-export-and-import-in-azure-bicep/)
- [Run PowerShell scripts with Azure Bicep](https://johnlokerse.dev/2022/12/04/run-powershell-scripts-with-azure-bicep/)
- [Seamlessly deploy Azure Front Door Premium with Private Endpoint to App Services with Azure Bicep](https://rios.engineer/seamlessly-deploy-azure-front-door-premium-with-private-endpoint-to-app-services/)
- [Simplify Azure DevOps agent management with Managed DevOps Pools](https://johnlokerse.dev/2024/10/14/simplify-azure-devops-agent-management-with-managed-devops-pools/)
- [Simplifying Azure IaC with Azure Bicep child resources](https://thecloudmarathoner.com/index.php/2022/03/01/simplifying-azure-iac-with-azure-bicep-child-resources/)
- [Simplifying Azure infrastructure deployment with Bicep: validation, what-if, and deployment](https://devtoolhub.com/simplifying-azure-infrastructure-deployment-with-bicep-validation-what-if-and-deployment/)
- [Subnetting in Azure Bicep](https://johnlokerse.dev/2023/08/21/subnetting-in-azure-bicep/)
- [Testing Azure Bicep User-Defined Functions using Bicep Console and Pester](https://johnlokerse.dev/2026/04/07/testing-azure-bicep-user-defined-functions-using-bicep-console-and-pester/)
- [Testing and Validation of Bicep Templates using PSRule](https://insight-services-apac.github.io/2023/12/13/psrule-bicep)
- [The Bicep deployer function](https://msftplayground.com/2025/01/bicep-deployer-function)
- [The Building Blocks of Infrastructure as Code with Azure Bicep](https://insight-services-apac.github.io/2024/07/11/azure-bicep-module-simple)
- [Three use cases for using GitHub Copilot with Azure Bicep](https://johnlokerse.dev/2023/02/27/three-use-cases-for-using-github-copilot-with-azure-bicep/)
- [Troubleshooting steps with the Azure Bicep Insert and system path errors](https://thecloudmarathoner.com/index.php/2023/03/08/my-troubleshooting-steps-with-the-azure-bicep-insert-and-system-path-errors/)
- [Use cases for GitHub Copilot and Bicep](https://insight-services-apac.github.io/2023/12/21/github-copilot)
- [Using the Microsoft Azure Bicep Graph Extension to Create Security Groups and Assign Roles in an Azure Landing Zone](https://mmachniak.net/2025/08/11/Bicep-Graph-Extension-ALZ-RBAC/)
- [What are Bicep Decorators](https://blog.builtwithcaffeine.cloud/posts/2025-10-bicep-decorators/)
- [What are the good options to manage sensitive info in Azure Bicep?](https://thecloudmarathoner.com/index.php/2021/11/16/managing-azure-bicep-sensitive-info-with-key-vault/)
- [What is new in Azure Bicep v0.4?](https://thecloudmarathoner.com/index.php/2021/07/30/what-is-new-in-azure-bicep-v0-4/)
- [Whitelisting your Public IP with Azure Bicep and PowerShell](https://luke.geek.nz/azure/whitelisting-your-public-ip-with-azure-bicep/)
  
### Community Tools

[Back To Top](#table-of-contents)

- [ARM (and Bicep) Template Toolkit Azure DevOps Extension](https://marketplace.visualstudio.com/items?itemName=Sam-Cogan.ARMTTKExtension)
- [AzAdvertizer](https://www.azadvertizer.net/)
- [Az-bootstrap - helps to set up Azure and GitHub environments for IaC projects](https://github.com/kewalaka/az-bootstrap)
- [Azure Resource Name Generator PowerShell Module - Bicep files generation](https://github.com/mimachniak/AzureResources-NameGenerator)
- [AzureNamer - web tool to generate CAF compliant Azure resource names and export Bicep](https://azurenamingconventions.com/)
- [Azure Databricks Bicep Local Deploy extension](https://github.com/Gijsreyn/bicep-ext-databricks)
- [Azure DevOps Bicep Local Deploy extension](https://github.com/johnlokerse/azure-devops-bicep-local-deploy)
- [Bicep Local Extension - Password Generator](https://github.com/mimachniak/bicep-ext-PassWordGenerator)
- [Bicep Playground](https://aka.ms/bicepdemo)
- [Bicep Testing Framework](https://anthony-c-martin.github.io/bicep-testing/#csharp)
- [Check-Azure-Bicep - pre-commit hooks for Azure Bicep validation](https://github.com/Azure4DevOps/check-azure-bicep)
- [CloudForge Bicep validator](https://cloud4ge.com/tools/bicep-validator) - check a Bicep snippet in the browser before deployment
- [GitHub Bicep Linting Action](https://github.com/marketplace/actions/bicep-linting)
- [A module to run Bicep using PowerShell - Bicep 3.0.0](https://www.powershellgallery.com/packages/Bicep/3.0.0)

### Community Repositories

[Back To Top](#table-of-contents)

- [AVM Resource Module: App Agent](https://github.com/lukemurraynz/avm-res-app-agent)
- [AVM Updater](https://github.com/gettothe-cloud/avm-updater)
- [AzInsider Dave Rendon](https://github.com/daveRendon)
- [Azure Agentic InfraOps Accelerator](https://github.com/jonathan-vella/azure-agentic-infraops-accelerator)
- [Azure Bicep Advent Calendar - An Azure Bicep journey from basic to advanced aligned to an Advent Calendar](https://insight-services-apac.github.io/2023/11/27/intro-advent-calendar)
- [Azure Bicep MCP Server Integration with other AI tools](https://github.com/johnlokerse/azure-bicep-mcp-integration-setup)
- [Azure Bicep Workshop - Deploy full stack app in Azure](https://github.com/erudinsky/Azure-Bicep-Workshop)
- [Azure Deployment Framework](https://github.com/brwilkinson/AzureDeploymentFramework)
- [Azure Update Manager Accelerator](https://github.com/ThojoUno/aumAccelerator)
- [azure-cloud-ai-visualizer](https://github.com/error505/azure-cloud-ai-visualizer)
- [Ba4bes/Bicep-NamingConvention](https://github.com/Ba4bes/Bicep-NamingConvention)
- [Bicep Databricks extension](https://github.com/Gijsreyn/bicep-ext-databricks)
- [Bicep Deploy What-If Without Write Permissions Demo](https://github.com/matsest/bicep-deploy-whatif-without-write-demo)
- [bicep-fabric-extension](https://github.com/awood-ops/bicep-fabric-extension)
- [Bicep Local Deploy doc generator](https://github.com/Gijsreyn/bicep-local-docgen)
- [Bicep Guide (advanced)](https://github.com/nnellans/bicep-guide/)
- [Bicep HTTP Extension](https://github.com/maikvandergaag/bicep-ext-http)
- [Bicep Local Samples](https://github.com/maikvandergaag/msft-bicep-local)
- [Bicep Samples](https://github.com/maikvandergaag/bicep)
- [brianveldman/bicep-ready-to-use-solutions](https://github.com/brianveldman/azure-bicep)
- [BuiltWithCaffeine - Bicep Snippets](https://github.com/builtwithcaffeine/bwc-bicep-repository)
- [Cloudflare Bicep Extension (Experimental)](https://github.com/riosengineer/cloudflare-bicep-deploy)
- [christosgalano/bicep-docs](https://github.com/christosgalano/bicep-docs)
- [ElYusubov/Learn-Bicep](https://github.com/ElYusubov/Learn-Bicep)
- [fberson/Getting-started-with-Bicep-Infrastructure-as-code-on-Azure](https://github.com/fberson/Getting-started-with-Bicep-Infrastructure-as-code-on-Azure)
- [fberson/wvd](https://github.com/fberson/wvd)
- [gbaeke/aks-bicep](https://github.com/gbaeke/aks-bicep)
- [globalbao/azure-policy-as-code](https://github.com/globalbao/azure-policy-as-code)
- [Governance-with-Bicep](https://github.com/ElYusubov/Governance-with-Bicep)
- [jamesatighe/AVD-BICEP](https://github.com/jamesatighe/AVD-BICEP)
- [jaydestro/aksbicep](https://github.com/jaydestro/aksbicep)
- [johnlokerse/azure-bicep-cheat-sheet](https://github.com/johnlokerse/azure-bicep-cheat-sheet)
- [johnlokerse/bicep-snippets](https://github.com/johnlokerse/bicep-snippets)
- [kevinevans1/learn-azure-bicep](https://github.com/kevinevans1/learn-azure-bicep)
- [lordlinus/databricks-all-in-one-bicep-template](https://github.com/lordlinus/databricks-all-in-one-bicep-template)
- [Master IaC with Azure Bicep at Global Azure Bootcamp Bulgaria 2025](https://github.com/slavizh/azure-bootcamp-2025)
- [NimbusIQ - AI Cloud Architect with Azure Bicep infrastructure deployment](https://github.com/lukemurraynz/NimbusIQ)
- [Packt Publishing - IaC with Azure Bicep](https://github.com/PacktPublishing/Infrastructure-as-Code-with-Azure-Bicep)
- [PSBicep - Bicep PowerShell Module](https://github.com/PSBicep/PSBicep)
- [PSBicep/BicepNet - A thin wrapper around Bicep that will load all bicep assemblies in a separate context](https://github.com/PSBicep/BicepNet)
- [PSRule - A cross-platform module to validate infrastructure as code (IaC) and objects using PowerShell rules.](https://github.com/microsoft/PSRule)
- [riosengineer/Bicepify - Easy to digest Bicep concept demo examples](https://github.com/riosengineer/Bicepify)
- [scautomation/Bicep-AzureMonitor-Sentinel](https://github.com/scautomation/Bicep-AzureMonitor-Sentinel)
- [Welasco/Bicep - Create Private AKS Cluster using Bicep](https://github.com/Welasco/Bicep)
- [your-azure-coach/bicep-azdevops](https://github.com/your-azure-coach/bicep-azdevops)

### Community Forums

[Back To Top](#table-of-contents)

- [Azure Bicep Discussions / Forum](https://github.com/Azure/bicep/discussions)
- [Azure Bicep Reddit](https://www.reddit.com/r/AzureBicep/)
- [Azure Bicep users LinkedIn community](https://www.linkedin.com/groups/13004126/)
- [Stackoverflow with Azure Bicep](https://stackoverflow.com/questions/tagged/azure-bicep)
