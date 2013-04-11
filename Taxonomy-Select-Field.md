Taxonomy select field. Displays a select input containing all terms within a given taxonomy.

![Taxonomy Select Field](https://f.cloud.github.com/assets/494927/369480/5e26cb28-a2d8-11e2-8065-5e0bfb8b7d72.png)

Uses [Select2](http://ivaynberg.github.io/select2/), a jQuery based replacement for select boxes.

## Args

* **id** string (required)
* **type** 'taxonomy_select' (required)
* **taxonomy** string (required)
* **repeatable** bool
* **cols** int [1-12]

## Example Usage

	array( 
		'id'       => 'example-field-taxonomy-select', 
		'name'     => 'Taxonomy Select Field', 
		'type'     => 'taxonomy_select', 
		'taxonomy' => 'category' 
	);