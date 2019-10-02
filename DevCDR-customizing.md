# DevCDR Server
## Instance Name and Title
INSTANCETITLE "Default Environment"
INSTANCENAME "Default"

## Hostname filtering
ComputernameRegex (.*?)

## Inventory
ScriptInventory inventory.ps1

## Compliance check
ScriptCompliance compliance_default.ps1

## Context Menu
plugin_ContextMenu.cshtml

# DevCDR Agent
## Fallback URL
## Inventory interval
## Compliancecheck interval
## Status interval
## Heartbeat properties