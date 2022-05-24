
![image](https://user-images.githubusercontent.com/17084006/170076537-2154fa4a-4097-44a2-9fd9-1b387101ecc3.png)

The select data field is probably the most interesting since it allows to select entities of different kinds.
  
This field is based on the [getEntityRecords](https://developer.wordpress.org/block-editor/reference-guides/data/data-core/#getentityrecords) function and by default, it only requests the following informations:  
  
```bash  
[
	'slug'   => 'select_pages',
	'type'   => 'selectData',
	'args'   => [
		'is_multiple'  => true,
		'is_clearable' => true,
		'data'         => [
			'kind'  => 'postType',
			'name'  => 'page',
			'value' => 'title.rendered',
		],
	],
	'labels' => [
		'label' => 'select_pages_label',
		'help'  => '',
	],
],
```