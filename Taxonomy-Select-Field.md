Taxonomy select field. Displays a select input containing all terms within a given taxonomy.

![taxanomy_select](https://cloud.githubusercontent.com/assets/1039236/5246598/d1de2d5a-7990-11e4-8b5f-0f9232b59d9c.png)

Uses [Select2](http://ivaynberg.github.io/select2/), a jQuery based replacement for select boxes.

## Args

### Required Args
* **id** (string) (required)
* **name** (string) (required) Field display name. Used as field label.
* **type** 'taxonomy_select' (required)

### Field Specific Args
* **taxonomy** (string) (required)
* **allow_none** (bool) Shows a blank option so the selection can be emptied
* **multiple** (bool) When true allows selection of multiple taxonomy terms

### Optional Generic Args
[See Optional Generic Args](https://github.com/humanmade/Custom-Meta-Boxes/wiki/Misc-Optional-Args)

## Example Usage

	array( 
		'id'       => 'example-field-taxonomy-select', 
		'name'     => 'Taxonomy Select Field', 
		'type'     => 'taxonomy_select', 
		'taxonomy' => 'category' 
	);