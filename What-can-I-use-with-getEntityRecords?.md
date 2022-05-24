The `selectData` field type of this library uses `getEntityRecords` that requires 2 arguments: `kind` and `entity`.  
And the field requires a third one: `value` (to display).  
  
List of kinds can be found [here](https://github.com/WordPress/gutenberg/blob/trunk/packages/core-data/src/entities.ts) or summarized below  
  
and we can therefore understand that the kinds/Entities available are:  

1 little console command to find the entities for a kind (replace postType with your kind):

`const entitiesConfig = wp.data.select( 'core' ).getEntitiesConfig('postType')`


| Kind  | Entity | Value (to display) |  Other available values with a command line |
| ------------- | ------------- | ------------- | ------------- |
| postType  | post  | title.rendered  | `const posts = wp.data.select( 'core' ).getEntityRecords('postType', 'post')`  |
| postType  | page  | title.rendered  | -  |
| postType  | attachment  | -  | -  |
| postType  | nav_menu_item  | -  | -  |
| postType  | wp_block  | -  | -  |
| postType  | wp_template  | -  | -  |
| postType  | wp_template_part  | -  | -  |
| postType  | wp_navigation  | -  | -  |
| taxonomy  | category  | -  | -  |
| taxonomy  | post_tag  | -  | -  |
| taxonomy  | nav_menu  | -  | -  |
| root  | media| -  | -  |
| root  | site  | -  | -  |
| root  | postType  | -  | -  |
| root  | taxonomy  | -  | -  |
| root  | sidebar  | -  | -  |
| root  | widget  | -  | -  |
| root  | widgetType  | -  | -  |
| root  | user  | -  | -  |
| root  | comment  | -  | -  |
| root  | menu  | -  | -  |
| root  | menuItem  | -  | -  |
| root  | menuLocation  | -  | -  |
| root  | globalStyles  | -  | -  |
| root  | theme  | -  | -  |
| root  | plugin  | -  | -  |
| root  | theme  | -  | -  |



  
