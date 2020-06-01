Your model might contain the `supports` parameter. 

This is an alias for the `post_type_supports` function from WordPress Core. 

[Full list of supported arguments](https://developer.wordpress.org/reference/functions/post_type_supports/#more-information).

Example:

	return [
		'active'       => true,
		'type'         => 'cpt',
		'name'         => 'book',
		...
		'supports'     => [
			'title',
			'author',
			'excerpt',
			'editor',
			'page-attributes',
			'thumbnail',
			'post-formats',
		],
		...
	];


