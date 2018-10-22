## Title:
```php
<?php } elseif ( is_singular('product') 
		|| (function_exists( 'is_shop' ) && is_shop() )
		|| is_tax( get_object_taxonomies('product') ) ) {
        if (!is_single()){
            $page_id = woocommerce_get_page_id('shop');
        } elseif (function_exists( 'jigoshop_init' ) && !is_singular()){
            $page_id = jigoshop_get_page_id('shop');
        }
        echo get_the_title( $page_id );

        if( is_tax() ){ ?>
            <small>: <?php echo single_cat_title( '', false ); ?></small>
        <?php }
?>
```
## Breadcrumbs
```php
<?php
/* Begin shop */
	if ( is_singular('product') 
		|| (function_exists( 'is_shop' ) && is_shop() )
		|| is_tax( get_object_taxonomies('product') ) ){
		if(class_exists( 'Woocommerce' )){
			woocommerce_breadcrumb(array('delimiter' => ' / ', 'wrap_before' => '<ul class="breadcrumb breadcrumb__t">', 'wrap_after' => '</ul>'));
		} elseif(function_exists( 'jigoshop_init' )){
			jigoshop_breadcrumb('/ ', '<ul class="breadcrumb breadcrumb__t">', '</ul>');
		}
/* End shop */
	} elseif (function_exists('breadcrumbs')) {
		breadcrumbs();
	};
?>
```