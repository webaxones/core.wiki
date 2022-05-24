
![image](https://user-images.githubusercontent.com/17084006/170043895-3ed1b542-c625-4cec-baa2-487c030aa451.png)

By default, datetime field only requests the following informations:  

Attention, the type is not datetime but datetime-local because the W3C dropped support for type@datetime.  
  
```bash
[
	'slug'   => 'opening_day_hour',
	'type'   => 'datetime-local',
	'labels' => [
		'label' => 'opening_day_hour_label',
		'help'  => 'opening_day_hour_help',
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array at the root of the entity declaration. Eg:  
  
```bash  
$declarations[] = [
	'entity'   => 'Webaxones\Core\Option\SettingGroup',
		'labels'   => [
			'opening_day_hour_label'    => __( 'Opening day/hour', 'webaxones-content' ),
			'opening_day_hour_help'     => __( 'Opening day/hour of the company', 'webaxones-content' ),
		],
```
  
But it is also possible to format the datetime field with an additional key called `args` which takes an array of the optional arguments that an [HTML 5 input type datetime-local](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/datetime-local#additional_attributes) can support.  
  
Example:  
  
```bash
[
	'slug'   => 'opening_day_hour',
	'type'   => 'datetime-local',
	'labels' => [
		'label' => 'opening_day_hour_label',
		'help'  => 'opening_day_hour_help',
	],
	'args'   => [
		'maxLength'   => '8',
		'minLength'   => '4',
		'pattern'     => '[a-z]{4,8}',
		'placeholder' => 'username',
		'size'        => '10',
		'required'    => true,
	],
],
```
    
    
This control displays a date selector on click.  
  
![image](https://user-images.githubusercontent.com/17084006/170046663-f028e4ad-c93f-42fd-a60d-5f557cb76950.png)
