
![image](https://user-images.githubusercontent.com/17084006/170826647-489451c5-3dad-4bc4-8bc3-4646c38f9815.png)


The section field is simply used to group other fields.  
The component used to group fields is the [Panel component](https://developer.wordpress.org/block-editor/reference-guides/components/panel/)  

The declaration of this field is quite simple:  
  
```bash
[
	'slug'   => 'wax_company_settings_information',
	'type'   => 'section',
	'labels' => [
		'label' => 'information_label',
		'help'  => '',
	],
	'children' => [
		[
			'slug'   => 'wax_company_settings_company_name',
			'type'   => 'text',
			'labels' => [
				'label' => 'company_name_label',
				'help'  => 'company_name_help',
			],
		],
		[
			'slug'   => 'wax_company_settings_company_addr',
			'type'   => 'text',
			'args'   => [
				'required' => false,
			],
			'labels' => [
				'label' => 'company_adr1_label',
				'help'  => 'company_adr1_help',
			],
		],
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array as for every field.
