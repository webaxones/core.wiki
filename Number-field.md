# Number field

![image](https://user-images.githubusercontent.com/17084006/170032225-a7dcd7e3-51a8-46a7-b24b-178ad966a69e.png)


By default, number field only requests the following informations:  
  
```bash
[
	'slug'   => 'nb_max_photos',
	'type'   => 'number',
	'labels' => [
		'label' => 'nb_max_photos_label',
		'help'  => 'nb_max_photos_help',
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array at the root of the entity declaration. Eg:  
  
```bash  
$declarations[] = [
	'entity'   => 'Webaxones\Core\Option\SettingGroup',
		'labels'   => [
			'nb_max_photos_label'    => __( 'Maximum number of photos', 'webaxones-content' ),
			'nb_max_photos_help'     => __( 'Maximum number of photos to display on the gallery', 'webaxones-content' ),
		],
```
  
But it is also possible to format the number field with an additional key called `args` which takes an array of the optional arguments that an [HTML 5 input type number](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/number#additional_attributes) can support.  
  
Example:  
  
```bash
[
	'slug'   => 'nb_max_photos',
	'type'   => 'number',
	'labels' => [
		'label' => 'nb_max_photos_label',
		'help'  => 'nb_max_photos_help',
	],
	'args'   => [
		'value'       => '0',
		'step'        => '1',
		'min'         => '0',
		'max'         => '100',
		'required'    => true,
	],
],
```
