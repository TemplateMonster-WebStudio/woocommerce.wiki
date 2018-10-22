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