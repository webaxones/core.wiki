![image](https://user-images.githubusercontent.com/17084006/172400884-b952fd50-ed55-4459-8fc7-f89ace25bf0f.png)


The repeater field is simply used to repeat a field or a group of fields.  

The declaration of this field is quite simple:  
  
```bash
[
	'slug'   => 'wax_company_settings_social_networks',
	'type'   => 'repeater',
	'labels' => [
		'label' => 'social_networks_label',
		'help'  => '',
	],
	'children' => [
		[
			'slug'   => 'wax_company_settings_network_name',
			'type'   => 'text',
			'labels' => [
				'label' => 'network_name_label',
				'help'  => 'network_name_help',
			],
		],
		[
			'slug'   => 'wax_company_settings_network_display',
			'type'   => 'checkbox',
			'args'   => [],
			'labels' => [
				'label' => 'network_display_label',
				'help'  => 'network_display_help',
			],
		],
		[
			'slug'   => 'wax_company_settings_network_logo',
			'type'   => 'image',
			'args'   => [],
			'labels' => [
				'label' => 'the_network_photo_label',
				'help'  => '',
			],
		],
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array as for every field.
