
![image](https://user-images.githubusercontent.com/17084006/170047595-d9ebed11-0c3c-4198-80f1-96ec32590481.png)


Toggle field only requests the following informations:  
  
```bash
[
	'slug'   => 'swimming_pool',
	'type'   => 'toggle',
	'labels' => [
		'label' => 'swimming_pool_label',
		'help'  => 'swimming_pool_help',
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array at the root of the entity declaration. Eg:  
  
```bash  
$declarations[] = [
	'entity'   => 'Webaxones\Core\Option\SettingGroup',
		'labels'   => [
			'swimming_pool_label'    => __( 'Swimming pool?', 'webaxones-content' ),
			'swimming_pool_help'     => __( 'Swimming pool on site?', 'webaxones-content' ),
		],
```
