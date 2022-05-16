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
  
## Declaration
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
- The entity key defines the entity to create by passing the class name.
(Classes are listed in the table below)
- The labels key passes all of the entity's labels requiring internationalization (both PostType & Taxonomy have a gender setting in labels, m by default).
- The settings key passes all the parameters the entity needs to be processed.
  
  
## List of entity classes

| Entity  | Class |
| ------------- | ------------- |
| Custom Post Type  | Webaxones\Core\Classification\PostType  |
| Custom Taxonomy  | Webaxones\Core\Classification\Taxonomy  |
| ACF Option Page  | Webaxones\Core\Option\AcfOptionsPage  |
| Native Option Page  | Webaxones\Core\Option\OptionsPage  |
| Group of settings  | Webaxones\Core\Option\SettingGroup  |
| Custom Role  | Webaxones\Core\Role\Role  |
| Custom Block Category  | Webaxones\Core\Editor\Categories\BlockCategory  |
| Custom Block Pattern Category  | Webaxones\Core\Editor\Categories\BlockPatternCategory  |

