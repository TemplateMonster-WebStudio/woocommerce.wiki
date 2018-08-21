```php
if( function_exists( 'is_shop_page' ) && is_shop_page() ){
	$sidebar = __( 'Shop sidebar', 'your-theme' );
}

if( function_exists( 'is_template_shop' ) && is_template_shop() ){
	$sidebar = __( 'Shop sidebar', 'your-theme' );
}

if ( ! dynamic_sidebar( $sidebar ) ) : ?>
```