**Welcome to the CAF-Policy-AMBA wiki!**

This IP Leverages using Azure CAF to deploy all recommended policies for Azure Cloud Governance and Azure Monitoring Baseline Alerts. 

AMBA : [Azure Baseline Alerts](https://azure.github.io/azure-monitor-baseline-alerts/patterns/alz/Monitoring-and-Alerting/)
Policies: [Azure Caf Policies ](https://github.com/Azure/Enterprise-Scale/wiki/ALZ-Policies)

**Required Inputs: **

Change the value of ALZMonitorResourceGroupName to the name of the resource group where the activity logs, resource health alerts, actions groups and alert processing rules will be deployed in.

Change the value of ALZMonitorResourceGroupLocation to specify the location for said resource group.

Change the value of ALZLogicappResourceId to the Logic app resource id to be used as action for the alerts (including Service Health alerts). Leave the value blank if no Logic app is used.

Change the value of ALZLogicappCallbackUrl to the Logic app callback url of the Logic app you want to use as action for the alerts (including Service Health alerts). Leave the value blank if no Logic app is used. To retrieve the callback url you can either use the Get-AzLogicAppTriggerCallbackUrl PowerShell command or navigate to the Logic app in the Azure portal, go to Logic app designer, expand the trigger activity (When an HTTP request is received) and copy the value in the URL field using the 2-sheets icon.