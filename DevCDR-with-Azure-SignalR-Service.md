DevCDR can use Azure SignalR Service instead of hosting an own SignalR Hub (https://docs.microsoft.com/en-us/azure/azure-signalr/signalr-overview). This allows to scale out and increase the max. amount of concurrent devices in DevCDR.
![azuresignalr](https://docs.microsoft.com/en-us/azure/azure-signalr/media/signalr-overview/managed-signalr-service.png)

>Note: An Azure SignalR Service Unit (Includes 1'000 concurrent connections per unit and 1'000'000 messages per unit/day) costs ~50$/Month. A max of 100 units can be configured.

# Setup

**NEW:** Since Version 2.0.0.29, you can use the "normal" Branch ServerCore21 tougether with Azure SignalR Service. There is no need to install a special version. Just follow the configuration in [Configure](https://github.com/rzander/DevCDR/wiki/DevCDR-with-Azure-SignalR-Service/_edit#configure)

~~You have to deploy a customized version from Branch [ServerCore_AzureSignalR](https://github.com/rzander/DevCDR/tree/ServerCore_AzureSignalR).~~ 

~~Just open: https://github.com/rzander/DevCDR/tree/ServerCore_AzureSignalR and click on~~

<a href="https://azuredeploy.net/?repository=https://github.com/rzander/DevCDR/tree/ServerCore21" target="_blank">
    <img src="http://azuredeploy.net/deploybutton.png"/>
</a>


# Configure
In the Azure App Service, go to Configuration and update the Azure:SignalR:ConnectionString with your Connection-String for your Azure SignalR Service:

![setting](https://github.com/rzander/DevCDR/blob/master/Wiki/azuresignalr.png)