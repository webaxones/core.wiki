The `selectData` field type of this library uses `getEntityRecords` that requires 2 arguments: `kind` and `entity`.  
And the field requires a third one: `value` (to display).  
  
List of kinds can be found [here](https://github.com/WordPress/gutenberg/blob/trunk/packages/core-data/src/entities.ts) or summarized below  
  
and we can therefore understand that the kinds/Entities available are:  

1 little console command to find the entities for a kind (replace postType with your kind):

`const entitiesConfig = wp.data.select( 'core' ).getEntitiesConfig('postType')`


| Kind  | Entity | Value (to display) |  Other available values with a command line |
| ------------- | ------------- | ------------- | ------------- |
| postType  | post  | title.rendered  | `const posts = wp.data.select('core').getEntityRecords('postType', 'post')`  |
| postType  | page  | title.rendered  | `const pages = wp.data.select('core').getEntityRecords('postType', 'page')`  |
| postType  | attachment  | -  | `const attachments = wp.data.select('core').getEntityRecords('postType', 'attachment')`  |
| postType  | nav_menu_item  | -  | `const nav_menu_items = wp.data.select('core').getEntityRecords('postType', 'nav_menu_item')`  |
| postType  | wp_block  | -  | `const wp_blocks = wp.data.select('core').getEntityRecords('postType', 'wp_block')`  |
| postType  | wp_template  | -  | `const wp_templates = wp.data.select('core').getEntityRecords('postType', 'wp_template')`  |
| postType  | wp_template_part  | -  | `const wp_template_parts = wp.data.select('core').getEntityRecords('postType', 'wp_template_part')`  |
| postType  | wp_navigation  | -  | `const posts = wp.data.select('core').getEntityRecords('postType', 'post')`  |
| taxonomy  | category  | -  | `const posts = wp.data.select('core').getEntityRecords('taxonomy', 'post')`  |
| taxonomy  | post_tag  | -  | `const posts = wp.data.select('core').getEntityRecords('taxonomy', 'post')`  |
| taxonomy  | nav_menu  | -  | `const posts = wp.data.select('core').getEntityRecords('taxonomy', 'post')`  |
| root  | media| -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | site  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | postType  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | taxonomy  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | sidebar  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | widget  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | widgetType  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | user  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | comment  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | menu  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | menuItem  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | menuLocation  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | globalStyles  | -  | `const posts = wp.data.select('core').getEntityRecords('root', 'post')`  |
| root  | plugin  | -  | `const plugins = wp.data.select('core').getEntityRecords('postType', 'root')`  |
| root  | theme  | -  | `const themes = wp.data.select('core').getEntityRecords('postType', 'root')`  |



  
