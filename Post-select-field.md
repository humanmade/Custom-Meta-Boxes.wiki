Post select field. Displays a select input allowing the user to select a post. 

By default, the last 5 posts are available. It is reccommended to use the 'use_ajax' argument, to populate the field options.

![Taxonomy Select Field](https://f.cloud.github.com/assets/494927/369480/5e26cb28-a2d8-11e2-8065-5e0bfb8b7d72.png)

Uses [Select2](http://ivaynberg.github.io/select2/), a jQuery based replacement for select boxes.

## Args

* **id** string (required)
* **type** 'post_select' (required)
* **use_ajax** bool
* **repeatable** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'       => 'example-field-post-select', 
		'name'     => 'Post Select Field', 
		'type'     => 'post_select', 
		'use_ajax' => true
	);