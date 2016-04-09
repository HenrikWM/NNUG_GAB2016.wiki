This is a collection of workshop assignments that was given during NNUG's Global Azure Bootcamp 2016 @ Bouvet on 16th of April 2016.

## Overview of assignments

* Use an integration technology of you own choice in Microsoft Azure to create an ERP Solution

## Before you begin

Before you begin work on the assignments, make sure you have all of the prerequisites:

* Have a PC with Visual Studio 2015 Community or higher with latest updates installed. Also, make sure you have Cloud Explorer available in Visual Studio and that you are logged in
* Have installed the latest version of Azure SDK
* Have an account for the Azure-portal with an active subscription
* Have an overview of how to get started using the [DocumentDB in Azure](https://azure.microsoft.com/en-us/documentation/articles/documentdb-dotnet-application/)

## Scenario

![Scenario diagram](https://raw.githubusercontent.com/HenrikWM/NNUG_GAB2016/master/src/Assets/GAB2016%20-%20Diagrams.png)
[View large version](https://raw.githubusercontent.com/HenrikWM/NNUG_GAB2016/master/src/Assets/GAB2016%20-%20Diagrams.png)

## Getting started

### Naming your Azure resources

We strongly recommend that you follow a naming convention when naming your Azure resources. This makes it easier for you to identity the resources used for GAB2016 and helps us understand your setup better should you need assistance.

Suggested naming convention for GAB2016: `nnug-gab2016-<your initials>-<app name>`
E.g.: `nnug-gab2016-hwm-employeerecords-api`

### Publishing to Azure

Publishing to Azure will require you to know what Resource Group you want your app to be placed in. It will also want a subscription to associate your app with. 

#### Log in with your Microsoft Live ID

To start things off you might want to ensure that you're logged in with your Microsoft Live ID account in Visual Studio. 1) Click on the link on the top right in Visual Studio. If you have been logged out then log in again. 
2) Choose a **Work or School Account** if you use an account that belongs in AD, most likely you want to click **Personal account**. 
3) Click the log in button

You might also want to open the **Cloud Explorer** window (View -> Cloud Explorer) and ensure that you are logged in there as well.

(screenshot)

#### Publishing an app

This guide will show you how to publish an **Azure API App** (ASP.NET 4.5.2 Templates) but the process is the same for the other Azure app templates as well.

1) Begin by right-clicking on the project in the **Solution Explorer** and in the context menu click **Publish**.
2) In the **Publish Web** window click on **Microsoft Azure App Service**
3) 
