If you have deployed DevCDR by using https://github.com/rzander/DevCDR/wiki/Deploy-to-Azure , updating the Server Instance is easy:
1. In Azure App Service, select your DevCDR instance
2. go to "Deployment Center"
3. Click on "Sync" to get the latest Version from GitHub
![Sync](https://github.com/rzander/DevCDR/blob/master/Wiki/DevCDRUpdate.png)
4. wait until the update is done.

Once the Server is updates, the Agent will update automatically triggered by the hourly compliance check.

> Note: all custom modifications (inventory.ps1 or compliance_default.ps1) will be overwritten. Configuration settings like Environment variable do **not** change.

