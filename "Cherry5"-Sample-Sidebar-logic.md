__sidebar.php__
```php
$sidebar_position = get_theme_mod( 'sidebar_position' );
$sidebar = 'sidebar';

if( function_exists( 'is_template_shop' ) && is_template_shop()
	|| function_exists( 'is_shop_page' ) && is_shop_page() ){

	$sidebar = 'sidebar-shop';

	if( is_shop_page() && function_exists('get_shop_sidebar_position')
		&& $shop_sidebar_position = get_shop_sidebar_position() ){

		$sidebar_position = $shop_sidebar_position;
    }
}

if ( ! is_active_sidebar( $sidebar ) || 'fullwidth' === $sidebar_position ) {
	return;
}
 ```
__inc/context.php__

Inside Layout classes function definition __`function %cherry5-sample%_get_layout_classes( $layout = 'content', $classes = array() ) {`__
```php
if( function_exists('is_template_shop') && is_template_shop()
    || function_exists('is_shop_page') && is_shop_page() ){

    $sidebar = 'sidebar-shop';

    if( is_shop_page() && function_exists('get_shop_sidebar_position')
        && $shop_sidebar_position = get_shop_sidebar_position() ){

        $sidebar_position = $shop_sidebar_position;
    }
}
```
__inc/hooks.php__

Inside Sidebar layout classes filter __`function %cherry5-sample%_set_sidebar_classes( $classes, $area_id ) {`__
```php
if ( 'sidebar' == $area_id 
    || 'sidebar-shop' == $area_id ) {
```
or
```php
if ( in_array( $area_id, array( 'sidebar', 'sidebar-shop' ) ) {
```
