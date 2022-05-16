# Location
  
This library requires creating a very simple plugin to use it.
  
And there are 2 possibilities to use this composer library:
1. install it globally to the site
2. install it in the folder of a plugin
  
In the first case, only the plugin will have access to the library, which means that all the declarations will have to be made in one and the same plugin.
  
In the second case, it is possible to create 1 plugin per entity or per entity category and all the plugins will have access to the library since it will be loaded globally. This solution is recommended since it will be possible to deactivate one feature and not the others.
  
It is thus possible to make 1 plugin for the CPTs, 1 plugin for the CTs, 1 plugin for the options pages, or 1 plugin for the CPTs and the CTs, 1 for the options…
  
## Case 1: install it globally to the site
  
Simply add the library to the global composer with:
```bash
composer require webaxones/core
```
  
## Case 2: install it in the folder of a plugin
  
Initialize composer inside the plugin folder with `composer init` or create a `composer.json` file manually and add this inside:

```bash
{
	"name": "my-site/my-example-plugin",
	"description": "Custom declarations",
	"license": "GPL-2.0",
	"authors": [
	  {
		"name": "My name",
		"email": "my@email.com"
	  }
	],
	"type" : "wordpress-plugin",
	"minimum-stability": "dev",
	"prefer-stable": true
}
```
Then add the library to it with this command inside the plugin folder:

```bash
composer require webaxones/core
```

# Create the plugin

Choose the entity to be created and refer to the menu in the sidebar