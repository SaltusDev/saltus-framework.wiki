The `saltus/framework/models/path` filter allows you to change the default `src/models` folder path that the framework uses to look for model files.

The legacy hook `saltus_models_path` is also supported for backward compatibility.

Usage (current hook):

```php
add_filter( 'saltus/framework/models/path', 'my_plugin_model_path' );

function my_plugin_model_path( $path ) {
	return 'includes/models';
}
```

Usage (legacy hook):

```php
add_filter( 'saltus_models_path', 'my_plugin_model_path' );

function my_plugin_model_path( $path ) {
	return 'includes/models';
}
```

