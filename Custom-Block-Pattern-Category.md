
Once the [the plugin is created](Plugin(s)), the declaration(s) can be added:

```php
<?php
/**
 * Plugin Name:       Example Custom Block Pattern Category
 * Author:            My Name
 * Text Domain:       wax-custom-content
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
 * Add custom block pattern category: Custom pattern category
 */
$declarations[] = [
	'entity'   => 'Webaxones\Core\Editor\Categories\BlockPatternCategory',
	'labels'   => [
		'title' => _x( 'My custom block pattern category', 'Custom block pattern category name', 'webaxones-content' ),
	],
	'settings' => [
		'slug' => 'webaxones_custom_pattern_category',
	],
];

Entities::process( $declarations );

```  

## Settings
  
As for all entities, `settings` starts with the `slug` key which identifies the entity and must be unique.  
