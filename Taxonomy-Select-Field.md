Taxonomy select field. Displays a select input containing all terms within a given taxonomy.

![Taxonomy Select Field](https://f.cloud.github.com/assets/494927/369480/5e26cb28-a2d8-11e2-8065-5e0bfb8b7d72.png)

Uses [Select2](http://ivaynberg.github.io/select2/), a jQuery based replacement for select boxes.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'taxonomy_select' (required)

### Field Specific Args
* **taxonomy** (string) (required)

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/misc-optional-args)

## Example Usage

	array( 
		'id'       => 'example-field-taxonomy-select', 
		'name'     => 'Taxonomy Select Field', 
		'type'     => 'taxonomy_select', 
		'taxonomy' => 'category' 
	);