The `selectData` field type of this library uses `getEntityRecords` that requires 2 arguments: kind and entity.  
And the field requires a third one: value (to display).  
  
## Kind

List of kinds can be found [here](https://github.com/WordPress/gutenberg/blob/trunk/packages/core-data/src/entities.ts)  
  
and we can therefore understand that the kinds/Entities available are:  

A little console command to find the entities for a kind: (replace postType with the wanted kind)
`const kindEntities = wp.data.select( 'core' ).getEntitiesConfig('postType')`


| Kind  | Entity |
| ------------- | ------------- |
| postType  | post  |
| postType  | page  |
| postType  | media  |
| postType  | menu-items  |
| postType  | blocks  |
| postType  | wp_template  |
| postType  | wp_template_part  |
| taxonomy  | wp_template_part  |
| postType  | wp_template_part  |
| postType  | wp_template_part  |
| postType  | wp_template_part  |
| root  | media|
| root  | site  |
| root  | postType  |
| root  | taxonomy  |
| root  | sidebar  |
| root  | widget  |
| root  | widgetType  |
| root  | user  |
| root  | comment  |
| root  | menu  |
| root  | menuItem  |
| root  | menuLocation  |
| root  | globalStyles  |
| root  | theme  |
| root  | plugin  |
| root  | theme  |



  
