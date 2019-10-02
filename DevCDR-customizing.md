This Page documents all the options to customize DevCDR without code modifications.

# DevCDR Server
When customizing the Server, it's important that all modifications will survive an update of the instance. The following options will not be modified during update.

## Instance Name and Title
Application settings:
* INSTANCETITLE = "Default Environment"
* INSTANCENAME = "Default"

## Hostname filtering
Application settings:
* ComputernameRegex = (.*?)

## Inventory
Application settings:
* ScriptInventory = inventory.ps1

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