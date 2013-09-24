Post select field. Displays a select input allowing the user to select a post. 

Use the 'query' argument to modify the posts that will be available as options. See the documentation on [WP Query](https://codex.wordpress.org/Class_Reference/WP_Query) for more information.

If the 'use_ajax' argument is set to true, the options are populated by an AJAX request when the select field is first clicked.

![Post Select Field](https://f.cloud.github.com/assets/494927/369481/5e254a28-a2d8-11e2-9654-ae759900f6d0.png)

Uses [Select2](http://ivaynberg.github.io/select2/), a jQuery based replacement for select boxes.

## Args

### Required Args
* **id** (string) (required)
* **type** 'post_select' (required)
* **name** (string) Field display name. Used as field label.

### Field Specific Args
* **query** (array) WP_Query args.
* **use_ajax** (bool)
* **allow_none** (bool) Add an extra "None" option (only applies when not using the Ajax select)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/misc-optional-args)

## Example Usage

	array( 
		'id'       => 'example-field-post-select', 
		'name'     => 'Post Select Field', 
		'type'     => 'post_select', 
		'use_ajax' => true,
		'query' => array( 
			'cat' => 8
		)
	);