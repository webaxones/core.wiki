# Text field

![image](https://user-images.githubusercontent.com/17084006/170029649-bc0b0d78-7211-4d87-8cad-449986aa6be0.png)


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
  
But it is also possible to format the text field with an additional key called `args` which takes an array of the optional arguments that an [HTML 5 input type text](https://developer.mozilla.org/fr/docs/Web/HTML/Element/Input/text#attributs_suppl%C3%A9mentaires) can support.  
  
Example:  
  
```bash
[
	'slug'   => 'company_name',
	'type'   => 'text',
	'labels' => [
		'label' => 'company_name_label',
		'help'  => 'company_name_help',
	],
	'args'   => [
		'maxLength'   => '8',
		'minLength'   => '4',
		'pattern'     => '[a-z]{4,8}',
		'placeholder' => 'username',
		'size'        => '10',
		'required'    => 1,
	],
],
```