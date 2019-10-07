# Prerequisites
To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
    * App Service
    * App Service Plan
    * Bot Channels Registration
    * Azure Function
    * Azure Storage Account
    * Cosmos DB
    * Application Insights
* A team with the users who will be sending messages with this app. (You can add and remove team members later!)
* A copy of the Celebration app GitHub repo (https://github.com/OfficeDev/microsoft-teams-celebrations-app/)


# Step 1: Register Azure AD applications

## Bot 
Register a **multi-tenant** Azure AD application with one secret. This is the Azure AD application for your bot, and it has to be a multi-tenant app because it will be used to register a service principal in the `botframework.com` tenant.
1. Log in to the Azure Portal for your subscription, and go to the “App registrations” blade at https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps.
2. Click on "New registration", and create an Azure AD application. 
   1. **Name**: The name of your Teams bot - if you are following the template for a default deployment, we recommend "Celebrations Bot".
   2. **Supported account types**: Select "Accounts in any organizational directory"
   3. Leave the "Redirect URI" field blank.
![multitenant_app_creation](https://user-images.githubusercontent.com/46955381/64065968-2607fe80-cc32-11e9-851a-329c6d5e3efb.png)
3. Click on the "Register" button. 
4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need it later. Verify that the "Supported account types" is set to **Multiple organizations**. 
![ClientID](https://user-images.githubusercontent.com/46955381/64066000-74b59880-cc32-11e9-982f-d77088f47591.png) 
5. On the side rail in the Manage section, navigate to the "Certificates & secrets" section. In the Client secrets section, click on "+ New client secret". Add a description for the secret, and choose when the secret will expire. Click "Add". 
![Secret](https://user-images.githubusercontent.com/46955381/64066063-42586b00-cc33-11e9-949e-6f5e4120f72c.png)
6. Once the client secret is created, copy its Value; we will need it later. 

## Teams app 
Register a **single-tenant** Azure AD application *in the tenant where you will be using the Celebrations app*. This is the app that will be used to authenticate your users.
1. Go back to the “App registrations” blade.
2. Click on "New registration", and create an Azure AD application. 
   1. **Name**: The name of your Teams app - if you are following the template for a default deployment, we recommend "Celebrations".
   2. **Supported account types**: Select "Accounts in this organizational directory only"
   3. Leave the "Redirect URI" field blank.
![singletenant_app_creation](https://user-images.githubusercontent.com/46955381/64065968-2607fe80-cc32-11e9-851a-329c6d5e3efb.png)
3. Click on the "Register" button. 
4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need it later. 
![ClientID](https://user-images.githubusercontent.com/46955381/64066000-74b59880-cc32-11e9-982f-d77088f47591.png) 

At this point you have 3 unique values: 
   * Application (client) ID for the bot (from the first app that you registered)
   * Client secret for the bot
   * Application (client) ID for the app (from the second app that you registered)


# Step 2: Deploy to your Azure subscription 
1. Click on the "Deploy to Azure" button below.
   [![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-celebrations-app%2Fmaster%2FDeployment%2Fazuredeploy.json)
2. When prompted, log in to your Azure subscription. 
3. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.
![CustomDeployment](https://user-images.githubusercontent.com/46955381/64066096-a24f1180-cc33-11e9-832a-1a1d6e96f269.png)
4. Select a subscription and resource group.
   * We recommend creating a new resource group.
   * The resource group location MUST be in a datacenter that supports: Application Insights; Azure Functions; App Service; Storage Accounts; Cosmos DB. For an up-to-date list, click [here](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=storage,app-service,monitor,service-bus,functions,cosmos-db), and select a region where all of the following services are available: 
     * Storage Accounts 
     * Application Insights 
     * Azure Functions 
     * App Service
     * Azure Cosmos DB
5. Fill in the various IDs in the template: 
   1. **Bot App ID**: The Application (client) ID for the bot 
   2. **Bot App Password**: The client secret for the bot 
   2. **Tab App Password**: The Application (client) ID for the app 

  Make sure that the values are copied as-is, with no extra spaces. The template checks that GUIDs are exactly 36 characters.

6. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters. 
7. Agree to the Azure terms and conditions by clicking on the check box "I agree to the terms and conditions stated above" located at the bottom of the page. 
8. Click on "Purchase" to start the deployment. 
9. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can **take up to an hour** for the deployment to finish. 
10. Once the deployment has finished, go to the deployment's "Outputs" tab, and note down the values. We will need them later.
    * **botId:** This is the Microsoft Application ID for the Celebrations app. For the following steps, it will be referred to as `%botId%`.
    * **appDomain:** This is the base domain for the Celebrations app. For the following steps, it will be referred to as `%appDomain%`.


# Step 3: Set up authentication

1. Go to the Azure AD app registration page for your Teams application. This is the *second* Azure AD app that you registered.
2. Under "Manage", click on "Authentication" to bring up authentication settings.
3. Add a new entry to "Redirect URIs":
    * **Type:** Web
    * **Redirect URI:** Enter `%appDomain%/TabAuth/Callback` for the URL e.g. `https://celebrations-xxxxx.azurewebsites.net/TabAuth/Callback`
4. Under "Implicit grant", check "ID tokens" and "Access tokens".
5. Click "Save" to commit your changes.

# Step 4: Create the Teams app packages 
1. Make sure you have cloned the app repository locally.
2. Open the `Manifest\manifest.json` file in a text editor.
3. Change the placeholder fields in the manifest to values appropriate for your organization.
   * `developer.name` ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
   * `developer.websiteUrl`
   * `developer.privacyUrl`
   * `developer.termsOfUseUrl`
4. Change the `<<appDomain>>` placholder in the "contentUrl" property to be the `%appDomain%` value e.g. "https://celebrations-xxxxx.azurewebsites.net/Tabs/Events".
5. Change the `<<botId>>` placeholder in the botId setting to be the `%botId%` value. This is the same GUID that you entered in the template under "Bot Client ID".
6. Create a ZIP package with the `manifest.json`,`color.png`, and `outline.png`. The two image files are the icons for your app in Teams.
   * Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.
![manifest](https://user-images.githubusercontent.com/49715764/63929614-5bb0ba00-ca6f-11e9-9fcd-4a66ff4d86d7.png)


# Step 5: Run the apps in Microsoft Teams
1.	If your tenant has sideloading apps enabled, you can install your app to a team by following the instructions below.
    * Upload package to a team using the Apps tab: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-using-the-apps-tab
    * Upload package to a team using the Store: https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#upload-your-package-into-a-team-or-conversation-using-the-store

2.	You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install: https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams

## Troubleshooting
Please see our [Troubleshooting](https://github.com/OfficeDev/microsoft-teams-celebrations-app/wiki/Troubleshooting) page.

