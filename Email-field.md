# Email field

![image](https://user-images.githubusercontent.com/17084006/170038153-eadc4274-3798-464b-80f4-b4483949dfd2.png)


By default, email field only requests the following informations:  
  
```bash
[
	'slug'   => 'company_email',
	'type'   => 'email',
	'labels' => [
		'label' => 'company_email_label',
		'help'  => 'company_email_help',
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array at the root of the entity declaration. Eg:  
  
```bash  
$declarations[] = [
	'entity'   => 'Webaxones\Core\Option\SettingGroup',
		'labels'   => [
			'company_email_label'    => __( 'E-mail address', 'webaxones-content' ),
			'company_email_help'     => __( 'E-mail address of the company', 'webaxones-content' ),
		],
```
  
But it is also possible to format the email field with an additional key called `args` which takes an array of the optional arguments that an [HTML 5 input type email](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/email#additional_attributes) can support.  
  
Example:  
  
```bash
[
	'slug'   => 'company_email',
	'type'   => 'email',
	'labels' => [
		'label' => 'company_email_label',
		'help'  => 'company_email_help',
	],
	'args'   => [
		'patterm'     => '.+@globex\.com',
		'size'        => '30',
		'required'    => true,
	],
],
```
