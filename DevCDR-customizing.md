This Page documents all the options to customize DevCDR without code modifications.

# DevCDR Server
When customizing the Server, it's important that all modifications will survive an update of the instance. The following options will not be modified during update.

## Instance Name and Title
You can customize the Instance Title and Name. 
> **Note:** Instance Title and Name will be visible without authentication. 
Application settings:
* INSTANCETITLE = "Default Environment"
* INSTANCENAME = "Default"

## Hostname filtering
Hostname filtering allows to specify a Rule (Regex) on Computernames so that only valid names will be able to send inventory and run compliance checks.
Application settings:
* ComputernameRegex = (.*?)

## Inventory
Inventory will be collected by running a PowerShell script hosted on the Server. You can change the name of the PowerShell file that is triggerred by the Agents. The PowerShell File must be copied into the same path as the default *inventory.ps1* (**wwwroot\jaindb**). Do not replace or modify *inventory.ps1* as this file will be replaced with the next server update.
Application settings:
* ScriptInventory = inventory.ps1
> **Note:** It's highly recommended to sign these PowerShell scripts.

## Compliance check
Application settings:
* ScriptCompliance = compliance_default.ps1

## Context Menu
additional File:
wwwroot\plugin_ContextMenu.cshtml

## Logging
Application settings:
* Log-SharedKey = 
* Log-WorkspaceID =

## Reporting
Application settings:
* REPORTUSER =
* REPORTPASSWORD =

# DevCDR Agent
## Fallback URL
## Inventory interval
## Compliancecheck interval
## Status interval
## Heartbeat properties

# JainDB
## Inventory forwarder
## Storage Providers

# Azure SignalR Service
* Azure:SignalR:ConnectionString = 