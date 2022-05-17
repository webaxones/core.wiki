# Custom Block Category

(adding, removing)


Once the [the plugin is created](Plugin(s)), the declaration(s) can be added:

```php
<?php
/**
 * Plugin Name:       Example Custom Block Category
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
 * Add custom block pattern category: Webaxones Patterns
 */
$declarations[] = [
	'entity'   => 'Webaxones\Core\Editor\Categories\BlockPatternCategory',
	'labels'   => [
		'label' => _x( 'Webaxones Patterns', 'Custom block pattern name', 'webaxones-content' ),
	],
	'settings' => [
		'slug'   => 'webaxones_patterns',
		'action' => 'add',
	],
];

/**
 * Remove custom block pattern category: test
 */
$declarations[] = [
	'entity'   => 'Webaxones\Core\Editor\Categories\BlockPatternCategory',
	'labels'   => [],
	'settings' => [
		'slug'   => 'test',
		'action' => 'remove',
	],
];

Entities::process( $declarations );

```  

## Settings
  
Block Pattern Categories can be created, modified or deleted.  
There is therefore an `action` key in `settings` which can have the following values: `add`, `remove`, `update`.  