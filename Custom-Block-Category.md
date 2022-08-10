
(adding, removing custom block categories)


Once the [the plugin is created](Plugin(s)), the declaration(s) can be added:

```php
<?php
/**
 * Plugin Name:       Example Custom Block Category
 * Author:            My Name
 * Text Domain:       webaxones-content
 * Domain Path:       /languages
 */
defined( 'ABSPATH' ) || exit;

// If you already have an autoload (for example if you are on Bedrock) you can remove these 3 lines, otherwise leave them.
if ( is_readable( __DIR__ . '/vendor/autoload.php' ) ) {
	require __DIR__ . '/vendor/autoload.php';
}

use Webaxones\Core\Entities\Entities;

Webaxones\Core\Library::init( 'webaxones-content' );

/**
 * Add custom block category: Webaxones blocks
 */
$declarations[] = [
	'entity'   => 'Webaxones\Core\Editor\Categories\BlockCategory',
	'labels'   => [
		'label' => _x( 'Webaxones Block category', 'Custom block category name', 'webaxones-content' ),
	],
	'settings' => [
		'slug'   => 'webaxones_blocks',
		'icon' => 'dashicons-admin-generic', /* Slug of a WordPress Dashicon or custom SVG */
		'action' => 'add', /* remove */
	],
];

/**
 * Remove custom block category: test
 */
$declarations[] = [
	'entity'   => 'Webaxones\Core\Editor\Categories\BlockCategory',
	'labels'   => [],
	'settings' => [
		'slug'   => 'test',
		'icon' => 'dashicons-admin-generic', /* Slug of a WordPress Dashicon or custom SVG */
		'action' => 'remove',
	],
];

Entities::process( $declarations );

```  

## Settings
  
As for all entities, `settings` starts with the `slug` key which identifies the entity and must be unique.  
Block Categories can be added or removed.  
There is therefore an `action` key in `settings` which can have the following values: `add` or `remove`.  
