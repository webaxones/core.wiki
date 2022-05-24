# Text field

By default, text field only requests the following informations:  
  
```bash
[
	'slug'   => 'company_name',
	'type'   => 'text',
	'labels' => [
		'label' => 'company_name_label',
		'help'  => 'company_name_help',
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array at the root of the entity declaration. Eg:  
  
```bash  
$declarations[] = [
    'entity'   => 'Webaxones\Core\Option\SettingGroup',
        'labels'   => [
            'company_name_label'    => __( 'Company name', 'webaxones-content' ),
            'company_name_help'     => __( 'Full name of the company', 'webaxones-content' ),
    ],
```