On this page you can get an overview over all CloudNet permissions.

### Ingame
|Permission|Description|
|----------|-----------|
|cloudnet.notify|players with this permission get a notification if a server starts or stops|
|cloudnet.fulljoin|players with this permission can join every full server/proxy|
|cloudnet.maintenance|players with this permission can join on proxys which are in maintenance|
|cloudnet.group.maintenance|players with this permission can join on servers which are in maintenance|
|cloudnet.joinpower.\<server-group\>|players with this permission can join on a serverGroup when the joinpower is equal to the serverGroup-joinPower.|
|cloudnet.signs.knockback.bypass|players with this permission bypasses the sign knockback if it is enabled|
|cloudnet.command.cloud|players with this permission can execute the command "/cloud"|
|cloudnet.command.cloud.\<subcommand\>|players with this permission can excecute a subcommand of "/cloud" (! they need the permission "cloudnet.command.cloud", too !)|
|cloudnet.command.permissions|players with this permission can excecute the command "/permissions"|
|cloudnet.command.cloudserver|players with this permission can excecute the commans "/cloudserver|
|cloudnet.command.resource|players with this permission can excecute the commans "/resource"|
|cloudnet.chat.color|players with this permission can use "&code" to write colored messages in the chat (the chat plugin needs to be installed)|

### Sub-Permissions of command "/cloud"
 The player needs the permission "cloudnet.command.cloud", too!
|Permission|Description|
|----------|-----------|
|cloudnet.command.cloud.whitelist|players with this permission can add/remove users from the whitelist|
|cloudnet.command.cloud.autoslot|players with this permission can enable/disable/set the AutoSlot|
|cloudnet.command.cloud.copy|players with this permission can copy a server into the template|
|cloudnet.command.cloud.startcs|players with this permission can start a cloudserver|
|cloudnet.command.cloud.start|players with this permission can start a server or proxy|
|cloudnet.command.cloud.maintenance|players with this permission can enable/disable the maintenance of a proxyGroup|
|cloudnet.command.cloud.maintenancegroup|players with this permission can enable/disable the maintenance of a serverGroup|
|cloudnet.command.cloud.stopgroup|players with this permission can stop all servers of an server or proxyGroup|
|cloudnet.command.cloud.stop|players with this permission can stop a specific server/proxy|
|cloudnet.command.cloud.setmaxplayers|players with this permission can set the maxplayers of a proxyGroup|
|cloudnet.command.cloud.log|players with this permission can create a web-serverlog|
|cloudnet.command.cloud.listgroups|layers with this permission can list all registred Proxy and Server Groups|
|cloudnet.command.cloud.listonline|players with this permission can list all online players|
|cloudnet.command.cloud.listservers|players with this permission can list all online servers|
|cloudnet.command.cloud.listproxys|players with this permission can list all online Proxys|
|cloudnet.command.cloud.list|players with this permission can list all online Servers, Wrappers and Proxys|
|cloudnet.command.cloud.version|players with this permission can see the CloudVersion|
|cloudnet.command.cloud.reload|players with this permission can reload the CloudSystem|
|cloudnet.command.cloud.reloadconfig|players with this permission can reload all Configurations of the CloudSystem|
|cloudnet.command.cloud.commandproxy|players with this permission can excecute a command on a specific Proxy|
|cloudnet.command.cloud.commandserver|players with this permission can excecute a command on a specific Server|
|cloudnet.command.cloud.useless-stopgroup|players with this permission can stop all unused Servers|
|cloudnet.command.cloud.debug|players with this permission can toggle the debug mode on the proxy|

### CloudNet-Core permissions
|Permission|Description|
|----------|-----------|
|cloudnet.command.clear|users with this permission can clear the Core-Console|
|cloudnet.command.clearcache|users with this permission can clear the process cache|
|cloudnet.command.cmd|users with this permission can excecute a command on a specific Server, Wrapper or Proxy|
|cloudnet.command.copy|users with this permission can copy a specific Server or Proxy into the Template|
|cloudnet.command.create|users with this permission can create a Wrapper, Server or ProxyGroup|
|cloudnet.command.delete|users with this permission can delete a serverGroup|
|cloudnet.command.help|users with this permission can show the help|
|cloudnet.command.info|users with this permission can get a specific ServerInformation|
|cloudnet.command.installplugin|users with this permission can install a plugin on a specific Server|
|cloudnet.command.list|users with this permission can get all online Servers, Wrappers and Proxys|
|cloudnet.command.log|users with this permission can create a web-serverLog|
|cloudnet.command.modules|users with this permission can list all active modules|
|cloudnet.command.reload|users with this permission can reload the CloudSystem|
|cloudnet.command.screen|users with this permission can open a Server or Proxy screen|
|cloudnet.command.shutdown|users with this permission can stop an specific Server, Proxy, Wrapper or a whole Group|
|cloudnet.command.statistic|users with this permission can show the statistics of the CloudSystem|
|cloudnet.command.stop|users with this permission can stop the CloudSystem|
|cloudnet.command.version|users with this permission can show the CloudVersion|

### CloudNet-Wrapper permissions
|Permission|Description|
|----------|-----------|
|cloudnet.command.clear|users with this permission can clear the Core-Console|
|cloudnet.command.clearcache|users with this permission can clear the process Cache|
|cloudnet.command.help|users with this permission can show the help|
|cloudnet.command.reload|users with this permission can reload the Wrapper|
|cloudnet.command.stop|users with this permission can stop the Wrapper|
|cloudnet.command.version|users with this permission can show the CloudVersion|