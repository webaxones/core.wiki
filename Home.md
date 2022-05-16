# Webaxones Core

Library allowing to easily create with an array:

- Custom Post Type
- Custom Taxonomy
- ACF Option Page
- Native Option Page
- Group of Settings attached to a native option page:
    - text
    - number
    - email
    - textarea
    - datetime-local
    - email
    - checkbox
    - toggle
    - image
- Custom Role (add, update and remove)
- Custom Block Category
- Custom Block Pattern Category (add, remove)

The array is an associative array with 3 main keys: entity, labels, and settings:
```PHP
[
	'entity'   => 'Webaxones\Core\Classification\PostType',
	'labels'   => [
	],
	'settings' => [
	],
];
```

