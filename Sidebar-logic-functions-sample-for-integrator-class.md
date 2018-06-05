```php
/**
* Determines whenever to show sidebar
* @return boolean
*/
public function maybe_show_sidebar(){
	return !is_singular('product') || is_shop() || is_tax( get_object_taxonomies('product') ) ;
}

/**
* Returns/renders classes for given context 
*/
public function wrapper_class($context='content', $echo=true){

	$class = '';

	if($this->maybe_show_sidebar()){
		$class = $this->get_context_config()[$context]['sidebar'];
	}else{
		$class = $this->get_context_config()[$context]['fullwidth'];
	}

	if( $echo ){
		echo $class;
	}else{
		return $class;
	}
}

/**
* Returns a context-config array for the wrapper_class method
* Can be filtered/extended through get_context_config filter
*/
public function get_context_config(){

	$context_config = array(
		'content' => array(
			'sidebar' => 'col-xs-12 col-sm-8 col-md-8 col-lg-8',
			'fullwidth' => 'col-md-12',
		),
		'sidebar' => array(
			'sidebar' => 'col-xs-12 col-sm-4 col-md-4 col-lg-4',
			'fullwidth' => '',
		),
	);

	return apply_filters( 'get_context_config', $context_config );
}
```