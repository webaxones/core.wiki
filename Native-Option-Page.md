# Native Option Page


Once the [the plugin is created](Plugin(s)), the declaration(s) can be added:

```php
<?php
/**
 * Plugin Name:       Example Native Option Page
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
 * Custom native option page: Company data
 */
$declarations[] = [
	'entity'   => 'Webaxones\Core\Option\OptionsPage',
	'labels'   => [
		'page_title' => _x( 'Company data', 'Option page title', 'webaxones-content' ),
		'menu_title' => _x( 'Parameters', 'Option page menu title', 'webaxones-content' ),
	],
	'settings' => [
		'slug'        => 'wax-company-settings',
		'location'    => 'top_level', /*'custom', 'dashboard', 'posts', 'pages', 'comments', 'theme', 'plugins', 'users', 'management', 'options'*/
		'parent_slug' => '', /* if location is "custom" */
		'capability'  => 'manage_options',
		'icon_url'    => 'dashicons-admin-generic',
		'position'    => 99,
	],
];

Entities::process( $declarations );

```