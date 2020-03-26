# Installable plugins

CloudNet offers administrators to automatically install plugins to servers and proxies without having to place them into each template themselves.  
The following table explains the propeties of the `installablePlugins` object in the [template configuration](https://github.com/CloudNetService/CloudNet/wiki/TemplateConfiguration):

| Name                 | Description                                                                                                                                                                        |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`               | The name of the plugin. This property is also used as the filename without the `.jar` suffix.                                                                                      |
| `pluginResourceType` | The [backend](https://github.com/CloudNetService/CloudNet/wiki/Template-Backends) to load the plugin from. Note the addendum about installable plugins at the bottom of the table. |
| `url`                | The URL used for the `URL` backend. This property absolutely points to the `.jar`-file of the plugin.                                                                              |

For `pluginResourceType` `MASTER` or `LOCAL` the directory `local/plugins` is used to retrieve plugins from. Plugins are cached with the `MASTER` backend and change might need a cache clear.