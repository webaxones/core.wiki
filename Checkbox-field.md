
![image](https://user-images.githubusercontent.com/17084006/170070141-711cf9db-7732-44e6-ac28-f4318d2727eb.png)


Checkbox field only requests the following informations:  
  
```bash
[
	'slug'   => 'free_wifi',
	'type'   => 'checkbox',
	'labels' => [
		'label' => 'free_wifi_label',
		'help'  => 'free_wifi_help',
	],
],
```
  
The `labels` key contains the keys for retrieving the labels from the `labels` array at the root of the entity declaration. Eg:  
  
```bash  
$declarations[] = [
	'entity'   => 'Webaxones\Core\Option\SettingGroup',
		'labels'   => [
			'free_wifi_label'    => __( 'Free wifi?', 'webaxones-content' ),
			'free_wifi_help'     => __( 'Free wifi on site?', 'webaxones-content' ),
		],
```
