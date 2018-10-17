### TemplateConfiguration
Here we will explain you, how to configure the Template and use the correct [Backends](https://github.com/CloudNetService/CloudNet/wiki/Template-Backends). (Example configuration [here](https://hastebin.com/pigufubenu.coffeescript))

Template
 * "name" here you can set the name of the template
 * "backend" [Backends](https://github.com/CloudNetService/CloudNet/wiki/Template-Backends)
 * "url" only when you use [Backend](https://github.com/CloudNetService/CloudNet/wiki/Template-Backends) "URL"

### BackendConfiguration
 * "LOCAL": default - the template is stored in the templates folder of the Wrapper. You have to copy every change to this folder
 * "Master": you have to save the templates in "CloudNet-Master\local\templates" as ".zip" file. Make sure, that the name of the template is the same as the given template name
 * "URL": you can save the ".zip" file wherever you want in the Internet. You have to set the "url" like that `"url": "https://cloudnetservice.eu/templates/Lobby-default.zip",`